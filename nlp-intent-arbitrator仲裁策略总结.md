# nlp-intent-arbitrator 仲裁策略总结

> 源码目录：`/Users/upuphone/project_xingji/nlp-intent-arbitrator`
>
> 核心结论：仲裁模型主要根据 query 输出各领域分类分数；置信度判断分散在 `MLArbitrator` 和模型后置策略中，对话状态主要由 `MultiturnStrategy` 处理。模型结果不会直接作为最终结果，而是要经过设备后置策略和兜底逻辑。

## 一、整体仲裁顺序

主流程位于 `src/main/java/com/upuphone/ai/kongming/MLArbitrator.java`，实际顺序如下：

```text
skip_arbitrator 直通
→ 普通多轮继承
→ 老车机 Clevertalk 多轮
→ 优先领域
→ 人工干预
→ 拒识
→ Grammar 满分结果
→ 垂域高置信度直选
→ 模型范围外领域直选
→ L3 模型分类
→ 车机/眼镜后置策略
→ 最终兜底
```

前面任意一步命中，都会直接返回，不再调用仲裁模型。

## 二、模型前的具体策略

### 1. `skip_arbitrator` 直通

某个垂域结果的 `skipArbitrator=true` 时，直接采用该结果，优先级最高。

同时，仲裁会收集各垂域分数：

- 只有 `score > 0.01` 才放入 `scoreDomains`，后续把它视为“有效召回”。
- 计算最高分、次高分时，`chitchat`、`reject`、`clevertalk` 会被特殊降权，避免它们正常参与最高分竞争。

对应代码：

- `MLArbitrator.java:104-153`
- `utils/AnswerComparator.java:13-38`

### 2. 普通多轮继承策略

满足多轮条件，并且上一轮领域本轮得分 `> 0.01`，直接继承上一轮领域，不走模型。

具体支持三种状态：

| 状态 | 继承条件 |
|---|---|
| `PROCESSING` | 上一轮就是 `PROCESSING`，且本轮候选领域等于上一轮获胜领域 |
| `FOLLOWUP` | 本轮该领域的 `dialogStatus=FOLLOWUP`，且领域等于上一轮领域 |
| `TOPIC_SWITCH` | 本轮该领域的 `dialogStatus=TOPIC_SWITCH`，且领域等于上一轮领域 |

三种情况都要求：当前事件时间与上一轮时间相差不超过 60 秒。

对应代码：`dialog/MultiturnStrategy.java:44-95`。

另外还有两个跳出多轮的特例，位于 `data/JudgeParams.java:78-95`：

- **微信多轮**：微信多人拨号过程中，如果其他领域以 `>=0.8` 的分数识别出全局取消动作，则取消微信多轮继承。
- **导航多轮**：导航或切换目的地过程中，当前结果带 `poi` 且处于 `PROCESSING`，但本轮最高分领域已不是导航，则取消导航继承，允许切换到其他领域。

### 3. 老车机 Clevertalk 多轮

满足任一条件就直接选择 `clevertalk`：

- 当前 `intentGroup != INTENTGROUP_TOPLEVEL`，认为仍处于老车机内部多轮。
- 当前 Clevertalk 子领域与上一轮相同，作为“弱多轮”判断。

其中媒体子领域如果识别到音乐类型，会规范化为 `music`，并通过 `arbitrator_clevertalk` 事件记录，供下一轮比较。

对应代码：

- `dialog/MultiturnStrategy.java:105-135`
- `data/InternalClevertalkParserResponse.java:25-75`

### 4. 优先领域策略

按照配置顺序检查：

1. `sayVisible >= 1`
2. `chitchat >= 1`

达到阈值就直接选中。因此这里的闲聊不是普通分数兜底，而是满分闲聊优先直通。

对应代码：

- `strategy/PriorityStrategy.java:31-48`
- `src/main/resources/application.conf:12-16`

### 5. 人工干预策略

调用 `intervention-svr`，以 `domain=arbitrator` 和原始 query 查询干预规则。命中后：

- 目标领域有效召回，即分数 `>0.01`：直接选择目标领域。
- 目标领域有结果但分数过低：车机转 `clevertalk`，眼镜转 `chitchat`。
- 没有目标领域结果：若目标是 `default`，返回拒识；否则同样走车机/眼镜兜底。
- 连兜底领域也没有：返回 `errorCode=1`。

对应代码：`strategy/InterventionStrategy.java:21-92`。

### 6. 拒识策略

`reject` 的触发阈值因设备而异：

- 车机：`reject >= 0.5`
- 其他设备：`reject >= 1.0`

触发后：

- 车机优先返回 `clevertalk`，没有则拒识。
- 眼镜直接返回拒识，`errorCode=1`。

注意：拒识策略排在多轮、优先领域和干预之后，所以这些策略可以覆盖拒识。

### 7. Grammar 满分直通

当最高分满足以下条件时，直接采用该 Grammar 结果，不调用模型：

```text
maxScore >= 1 且 nluSource == "grammar"
```

### 8. 垂域高置信度直选

满足下面任意一组条件，就信任垂域自己的分数：

```text
maxScore > 0.95 且 secScore < 0.7
```

或者：

```text
maxScore >= 0.6 且 secScore <= 0.1
```

前者表示“最高分很高，且与次高分拉开差距”；后者表示“最高分尚可，且几乎没有竞争领域”。

对应代码：`MLArbitrator.java:251-256`。

### 9. 模型范围外领域直选

如果最高分领域不在模型支持的标签集合中，并且 `maxScore > 0.01`，直接采用该领域。

也就是说，模型不认识的垂域不会被强行映射成模型标签。

## 三、模型后的设备策略

模型只提供 Top1 标签及分类分数，然后分车机和眼镜处理。

### 1. 车机策略

对应代码：`strategy/JudgeVehicleStrategy.java:28-53`。

1. 模型标签不在车机开放领域中，改成 `other`。
2. 如果模型选择 `other`，且音乐领域是“整句仅为歌名”并且音乐分数 `>=0.8`，设计上应改选 `music`。
3. 如果模型选择的领域没有有效召回：
   - `maxScore >= 0.8 && secScore < 0.6`：改选垂域最高分领域。
   - 否则选择 `other`。
4. 最终把 `other` 转成 `clevertalk`。

车机开放领域为：

```text
phonecall、music、navigation、other、clevertalk
```

### 2. 眼镜策略

对应代码：`strategy/JudgeGlassStrategy.java:28-51`。

1. 模型标签不在眼镜开放领域中，改成 `other`。
2. 模型选择 `other` 或 `chitchat`，但整句仅为歌名且音乐分数 `>=0.8`，改选 `music`。
3. 模型选择的领域没有有效召回：
   - `maxScore > 0.6`：改选垂域最高分领域。
   - 否则选择 `other`。
4. 如果最终选择 `chitchat`，但没有有效 `reject`，且其他垂域最高分 `>0.7`，则改选最高分领域，避免高置信业务请求落入闲聊。

眼镜开放领域为：

```text
phonecall、music、navigation、other、systemsetting、
chitchat、application、longtail、global
```

## 四、最终兜底

模型处理完成后，如果选中的领域没有对应 parser 结果：

1. 优先返回 `clevertalk`。
2. 其次返回 `chitchat`。
3. 两者都没有，返回 `errorCode=3`，表示不理解。

如果模型调用失败、没有返回标签，则先保留垂域最高分领域作为默认选择。

## 五、需要特别注意的现状

### 1. 模型置信度阈值目前没有启用

配置里虽然有音乐 `0.9`、导航 `0.9`、电话 `0.8`，但 `useProbThreshhold=false`，所以不会根据这些阈值把模型结果降为 `other`。

当前模型后置策略主要使用 Top1 标签，没有真正使用 `l3_model_score` 做判断。

### 2. 车机“整句歌名改选音乐”疑似无效

特征写入了 `featureInfos`，车机代码却检查 `ruleParams.has("music_single_entity")`，两边容器不一致；眼镜读取的是 `featureInfos`，逻辑是一致的。

### 3. 领域跳转策略未生效

`DomainJumpStrategy` 整个类都被注释，当前没有生效的领域跳转白名单策略。

### 4. 连续对话过滤不在当前服务执行

连续对话的额外过滤逻辑调用已注释，代码注明已移到 `api-server`，不属于当前仲裁服务的实际执行链路。

## 六、策略职责归纳

| 策略类别 | 主要职责 | 是否使用模型 |
|---|---|---|
| 直通与优先策略 | 处理 `skip_arbitrator`、可见即可说、满分闲聊 | 否 |
| 多轮策略 | 根据历史获胜领域、对话状态和 60 秒时效继承领域 | 否 |
| 干预策略 | 按人工配置强制选择目标领域或执行兜底 | 否 |
| 置信度策略 | 根据垂域最高分、次高分、拒识分及 Grammar 分数直选 | 否 |
| 模型分类 | 在前置策略均未命中时，根据 query 给出领域 Top1 和分类分数 | 是 |
| 设备后置策略 | 根据开放领域、垂域召回和设备差异修正模型结果 | 使用模型结果 |
| 最终兜底 | 处理模型失败、目标领域无 parser 等异常情况 | 间接使用 |

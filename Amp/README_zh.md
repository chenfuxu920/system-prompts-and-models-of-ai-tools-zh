# 如何获取 [Amp](https://ampcode.com) 的系统提示词

1. 在 VScode 中使用 Amp 登录
2. 向 Amp 发送一个简短的查询
3. 按住 Alt (Windows) 或 Option (macOS) 并点击工作区按钮

![](./view-thread-yaml.png)

4. 点击查看 Thread YAML

# 注意事项

Amp 使用的系统提示词是针对 Sonnet 4.x 优化的，并且将其他 LLM 注册为工具（"the oracle"）。如果想要获取针对 `GPT-5` 优化的系统提示词，需要在 VSCode 用户设置中配置以下内容，然后再次按照上述步骤操作

```json
{
    "amp.url": "https://ampcode.com/",
    "amp.gpt5": true
}
```

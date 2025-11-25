# Vibe Coding
工具会变，思维不变。无论用什么编辑器、什么 AI，写好代码的核心原则——清晰的逻辑、优雅的设计、健壮的测试——这些永远不会过时。

* How to ask a good question

## Tips
### 1.  让 AI 更懂你的想法：文档驱动开发
- Write your design document, comments first, then ask Cursor to finish the rest of the work
- Ask cursor to write the interface with comments, review and revise them
- Let cursor generate or modify comments, then you can modify document, let cursor change code

### 2. 让 AI 更懂你的意图:  测试驱动开发
1. TDD: 先定义你测试用例，然后让 Cursor 生成代码
2. BDD: 用 Gherkin 语法写场景，然后让 Cursor 生成代码

### 3. 让 AI 小步快跑, 增量开发
1. 一次只做一件事, 只实现一个功能, 只改一个问题
2. Git Diff, Source Tree, and Beyond Compare
3. Review the changes that the cursor made by yourself or with another tool
such as https://10.100.212.8/?title=Code%20Review&module=review

### 4. 让 AI 明白你的指令 Prompt with enough context
1. Prompt collection and optimization: R-CAR, CRISPE, BORE
    1. https://10.100.212.8/prompts.html
2. Let AI write the prompt for you

### 5. 让 AI 插上翅膀 Integrate with MCP and tools
- Use good MCP servers
- Write your MCP server 
Example -  Let cursor generate the following cursor tips 


## Basic

R-CAR

![image](https://github.com/user-attachments/assets/8d716770-3541-49b2-85d0-a8a419dbfd58)


* System Prompt: 
  - Role and capability of LLM and yourself
* User Prompt:
  - Context: background of the task or question
  - Action: What do you want LLM to do?
  - Result expectation: What output style and format?

## Elements
* Instruction - a specific task or instruction you want the model to perform
* Context - external information or additional context that can steer the model to better responses
* Input Data - the input or question that we are interested to find a response for
* Output Indicator - the type or format of the output.

## Framework

![image](https://github.com/user-attachments/assets/99135b27-3b1c-490a-8a20-fbb9a4471c57)

### R-CAR framework

Step | Example Prompt
-- | --
Role | `你是一名在前后端经验丰富的全栈程序员和科普博客作者。`
Context | `该博客的受众是喜欢软件开发的爱好者, 以及想提高技术水平与视野的专业程序员。`
Action | `请写一篇可观测性工程的博客, 讲讲它的概念,框架与代码库的概述，包括各个框架与代码库的优缺点。并通过实际案例和案例研究来说明这些框架的最佳实践。`
Result | `在回复时，使用轻松幽默, 深入浅出的写作风格, 并以 Markdown 格式输出。`


### CRISPE Prompt Framework
* Capacity and Role: What role (or roles) should ChatGPT act as?
* Insight: Provides the behind the scenes insight, background, and context to your request.
* Statement: What you are asking ChatGPT to do.
* Personality: The style, personality, or manner you want ChatGPT to respond in.
* Experiment: Asking ChatGPT to provide multiple examples to you.

### example 1

Step | Example Prompt
-- | --
Capacity and Role | `Act as an expert on software development on the topic of machine learning frameworks, and an expert blog writer.`
Insight | `The audience for this blog is technical professionals who are interested in learning about the latest advancements in machine learning.`
Statement | `Provide a comprehensive overview of the most popular machine learning frameworks, including their strengths and weaknesses. Include real-life examples and case studies to illustrate how these frameworks have been successfully used in various industries.`
Personality | `When responding, use a mix of the writing styles of Andrej Karpathy, Francois Chollet, Jeremy Howard, and Yann LeCun.`
Experiment | `Give me multiple different examples.`



## Tips
![image](https://github.com/user-attachments/assets/ef9bcf98-b74a-442e-85d7-527f54f6f4d6)

### zero-shot 零样本
![image](https://github.com/user-attachments/assets/d2cfd907-4c18-458b-a238-a2a585172f43)

### few-shot 少量样本
![image](https://github.com/user-attachments/assets/7e77da34-312e-4315-89b3-1ee374141d87)

### Thought Generation 思维生成

![image](https://github.com/user-attachments/assets/3adf2c99-3a1d-49e9-a96b-2a7bd07d7416)

### Ensembling 组装

![image](https://github.com/user-attachments/assets/324f0d55-d392-41cb-ba06-7685d29e5eba)

### self-criticism 自我批评

![image](https://github.com/user-attachments/assets/1a30fabf-5135-4ec4-83eb-881d8d0b7758)

### Decomposition
![image](https://github.com/user-attachments/assets/ec3eb850-9917-4b14-9b22-ee2af03e201e)

## Programming Prompts

1. You are an export in {language}, please explain how the {function} works in {language} in a simple and understandable way
1. You are an export in {language}, please show me best practices for writing {function} in {language} in a simple and understandable way
1. You are an export in {language}, please write a {function_name} function for {function_desc}. It accepts {input_parameters} and returns {output_result}
1. You are an export in {language}, please recommend a suitable framework for {function} about {feature} that following 4L principle (Lots of people use it, Lots of learning materials, Lots of successful cases, License is free)
1. You are an export in {language}, please explain what is the correct syntax for {function} in {language} in a simple and understandable way witch examples
1. You are an expert at system design and architecture, please tell me how to design a {system} for {business}. The technology stack is {technologies}.
1. You are an export in {language}, please complete the following code snippet according to the code comments and provide a complete set of unit test cases.
1. You are an expert of {language1} and {language2}, please convert the below code snippet from {language1} to {language2]:
1. You are an expert in {language} and {frameworks}, please use {frameworks} to generate CRUD code of corresponding controller, service and repository classes for the following entity classes.
1. You are an export in {language}, please optimize the following {language} code for '{explain}' to make it more {purpose}:
1. You are an export in {language}, please review the following [language] code for code smells and suggest improvements: 
1. You are an export in {language}, please teach me how to fix {issue} of the following {language} code which is for '{explain}':
1. You are an export in {language}, please refactor the given {language} code to improve its error handling and resilience:
1. You are an expert in {language} and {domain}, please suggest for designing an effective data model for {project} which is for {explain}:
1. You are a {language} interpreter/compiler, please execute the following {language} code, and tell me the execution result, or something wrong if there are any errors of syntax or logic
1. You are an export in {language}, please write unit tests for the following code that is for {explain} using {framework}
2. You are an expert in {language} and {domain}, and you are also a professional document writer, please write documentation for the code below. You should include detailed instructions to allow a developer to undestand and execute easily, also explain what the code does, and possible vulnerabilities that exist in this code: 
3. You are an expert in {language} and {domain}, please explain the architecture of {framework} and main workflow in a simple and understandable way, also provide some UML diagrams and examples, so that I can have a deeper understanding.
4. You are an expert in {language} and {domain}, please add metrics and log for the following {language} code that {explain}, so that I can measure its performance and easy troubleshooting 
5. You are an export in {language}, {domain} and DevOps, please write a CI(Continue Integration) script by {tool} for {project} that is for {explain}
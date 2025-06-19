## ollama
* 在本地使用，需要先安装ollama，并启动ollama服务，参考 https://ollama.com/docs/installation

```
% ollama ps
NAME            	ID          	SIZE  	PROCESSOR	UNTIL
codellama:latest	8fdf8f752f6e	9.4 GB	100% GPU 	About a minute from now
% ollama list
NAME            	ID          	SIZE  	MODIFIED
codellama:latest	8fdf8f752f6e	3.8 GB	3 days ago

% ollama run codellama:latest

>>> who are you?

I am LLaMA, an AI assistant developed by Meta AI that can understand and respond to human input in a conversational manner. I am trained on a massive dataset of text from the internet and can answer questions, provide information, and engage
in conversation on a wide range of topics.
```

### ollama environment

* OLLAMA_MODELS：模型文件存放目录，默认目录为当前用户目录
  -（Windows 目录：C:\Users%username%.ollama\models
  - MacOS 目录：~/.ollama/models
  - Linux 目录：/usr/share/ollama/.ollama/models

* OLLAMA_HOST：Ollama 服务监听的网络地址，默认为127.0.0.1，如果允许其他电脑访问 Ollama（如：局域网中的其他电脑），建议设置成0.0.0.0，从而允许其他网络访问
* OLLAMA_PORT：Ollama 服务监听的默认端口，默认为11434，如果端口有冲突，可以修改设置成其他端口（如：8080等）
* OLLAMA_ORIGINS：HTTP 客户端请求来源，半角逗号分隔列表，若本地使用无严格要求，可以设置成星号，代表不受限制
* OLLAMA_KEEP_ALIVE：大模型加载到内存中后的存活时间，默认为5m即 5 分钟（如：纯数字如 300 代表 300 秒，0 代表处理请求响应后立即卸载模型，任何负数则表示一直存活）；我们可设置成24h，即模型在内存中保持 24 小时，提高访问速度
* OLLAMA_NUM_PARALLEL：请求处理并发数量，默认为1，即单并发串行处理请求，可根据实际情况进行调整
* OLLAMA_MAX_QUEUE：请求队列长度，默认值为512，可以根据情况设置，超过队列长度请求被抛弃
* OLLAMA_DEBUG：输出 Debug 日志标识，应用研发阶段可以设置成1，即输出详细日志信息，便于排查问题
* OLLAMA_MAX_LOADED_MODELS：最多同时加载到内存中模型的数量，默认为1，即只能有 1 个模型在内存中

### ollama web ui
* refer https://docs.openwebui.com/ and https://github.com/open-webui/open-webui
```

docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway -v open-webui:/app/backend/data --name open-webui ghcr.io/open-webui/open-webui:main

docker run -d --network=host -v open-webui:/app/backend/data -e OLLAMA_BASE_URL=http://127.0.0.1:11434 --name open-webui ghcr.io/open-webui/open-webui:main
```

or
```
pip install open-webui
open-webui serve

```

### ollama commands
* 显示模型: ollama list
* 下载模型: ollama pull nomic-embed-text


### ollama api

refer https://github.com/jmorganca/ollama/blob/main/docs/api.md

* generate
```shell
curl http://localhost:11434/api/generate -d '{
  "model": "codellama:latest",
  "prompt": "reactor 和 proactor 模式有什么区别？"
}'
```

* chat接口的使用样例：
```shell
curl http://localhost:11434/api/chat -d '{
  "model": "codellama:latest",
  "messages": [
    { "role": "user", "content": "reactor 和 proactor 模式有什么区别？" }
  ]
}'
```

* structure output
```
curl -X POST http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{
  "model": "llama3.1",
  "messages": [{"role": "user", "content": "Tell me about Spring Framework."}],
  "stream": false,
  "format": {
    "type": "object",
    "properties": {
      "code_repo": {
        "type": "string"
      },
      "reference": {
        "type": "string"
      },
      "tutorial": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    },
    "required": [
      "code_repo",
      "reference",
      "tutorial"
    ]
  }
}'
```
# tips

* post with json
```
curl -X POST https://host/api/v1/commands
   -H 'Content-Type: application/json'
   -H 'Tracking-Id: 2023-02-02_11-12-13'
   -d '{"name":"docker","args":"ps -a"}
```

* post example
```
curl --location 'http://127.0.0.1:5000/api/v1/commands' \
--header 'Content-Type: application/json' \
--header 'Tracking-Id: 2023-02-02_11-12-13' \
--data '{
"name":"docker",
"args": "ps -a",
"verify_code": "gTHGXkZ55J"
}'
```

# FAQ
## 如何用 curl 查看站点证书信息
要通过`curl`查看网站的证书信息，你可以使用`-k`或`--insecure`选项来允许`curl`连接到HTTPS网站，然后使用`--cacert`选项指定一个证书文件，或者使用`--capath`指定包含多个证书文件的目录。此外，还可以使用`-v`或`--verbose`选项来获取详细的连接信息，包括证书信息。

以下是一些基本的命令示例：

1. **查看证书信息**：
   ```bash
   curl -v https://example.com
   ```
   运行这个命令会显示详细的连接信息，包括证书信息。

2. **忽略证书验证**：
   ```bash
   curl -k https://example.com
   ```
   使用`-k`或`--insecure`选项允许`curl`连接到HTTPS网站，即使服务器的SSL证书不是由已知的证书颁发机构签发的。

3. **使用自定义的CA证书**：
   ```bash
   curl --cacert /path/to/cacert.pem https://example.com
   ```
   使用`--cacert`选项指定一个自定义的CA证书文件。

4. **使用CA证书目录**：
   ```bash
   curl --capath /path/to/certs_directory https://example.com
   ```
   使用`--capath`选项指定一个包含多个CA证书文件的目录。

5. **显示SSL证书**：
   ```bash
   curl -s --show-cert https://example.com
   ```
   使用`--show-cert`选项会显示服务器的SSL证书。

6. **显示SSL证书和详细连接信息**：
   ```bash
   curl -v --show-cert https://example.com
   ```
   结合`-v`和`--show-cert`选项，可以同时显示详细的连接信息和SSL证书。

请根据你的具体需求选择合适的选项。如果你需要进一步的帮助或有特定的场景，请提供更多的信息，以便我能提供更具体的指导。
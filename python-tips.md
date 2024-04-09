# General

## setup pip mirror
```
mkdir -p ~/.pip
cat <<EOF > ~/.pip/pip.conf
 [global]
 trusted-host =  mirrors.aliyun.com
 index-url = http://mirrors.aliyun.com/pypi/simple
EOF
```

或者
```
pip install -i https://mirrors.ustc.edu.cn/pypi/web/simple package
```

设为默认[](https://mirrors.ustc.edu.cn/help/pypi.html#id6)
升级 pip 到最新的版本 (>=10.0.0) 后进行配置：

# 使用本镜像站来升级 pip
```
pip install -i https://mirrors.ustc.edu.cn/pypi/web/simple pip -U
pip config set global.index-url https://mirrors.ustc.edu.cn/pypi/web/simple
```
* upgrade pip
```
pip -m venv venv
source venv/bin/activate
pip install --upgrade pip
```
## debug by pdb

### 非侵入式方法（不用额外修改源代码，在命令行下直接运行就能调试）
```
python3 -m pdb filename.py
```
### 侵入式方法（需要在被调试的代码中添加一行代码然后再正常运行代码）
```
import pdb;pdb.set_trace()
```

## Install anaconda by docker

```
docker pull continuumio/anaconda3
docker run -i -t continuumio/anaconda3 /bin/bash

# start jupyter notebook server
docker run -i -t -p 8888:8888 continuumio/anaconda3 /bin/bash -c "\
    conda install jupyter -y --quiet && \
    mkdir -p /opt/notebooks && \
    jupyter notebook \
    --notebook-dir=/opt/notebooks --ip='*' --port=8888 \
    --no-browser --allow-root"
```

## How to generate a requirements.txt file:

```
pip freeze > requirements.txt

# or
pip install pipreqs
pipreqs .
```
# jupyter notebook
```
nohup ./bin/jupyter notebook --ip 10.224.122.78 --port 8888 &
```
# Selenium

```
pip install selenium

```

* Download web drivers

Web Driver | URL
---|----
Chrome: | https://sites.google.com/chromium.org/driver/
Edge: | https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/
Firefox: | https://github.com/mozilla/geckodriver/releases
Safari: | https://webkit.org/blog/6900/webdriver-support-in-safari-10/


# General

## setup pip mirror
```
mkdir ~/.pip
cat <<EOF > ~/.pip/pip.conf
 [global]
 trusted-host =  mirrors.aliyun.com
 index-url = http://mirrors.aliyun.com/pypi/simple
EOF
```

* upgrade pip
```
pip -m venv venv
source venv/bin/activate
pip install --upgrade pip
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


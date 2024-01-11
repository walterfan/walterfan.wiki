## installation

```sh
mkdir -p ~/miniconda3
curl https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-arm64.sh -o ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm -rf ~/miniconda3/miniconda.sh

# After installing, initialize your newly-installed Miniconda. The following commands initialize for bash and zsh shells:

~/miniconda3/bin/conda init bash
~/miniconda3/bin/conda init zsh

```

## make configuration for mirror

```sh
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --set show_channel_urls yes

```

## create and activate venv

```sh
conda install python=3.10
conda create -n venv310 python=3.10
conda activate venv310

conda install jupyter
conda install pandas

#conda deactivate venv310
```

## use jupyter notebook

```sh
# start it
jupyter notebook
# generate config - $HOME/.jupyter/jupyter_notebook_config.py
jupyter notebook --generate-config

# set password
jupyter notebook password

# using ssl
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout mykey.key -out mycert.pem
jupyter notebook --certfile=mycert.pem --keyfile mykey.key

```

## Reference
* https://jupyter-notebook.readthedocs.io/en/5.7.1/public_server.html
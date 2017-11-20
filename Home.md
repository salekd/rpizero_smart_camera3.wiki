https://www.openfaas.com/
https://blog.alexellis.io/first-faas-python-function/



git clone https://github.com/openfaas/faas

docker swarm init

curl -sSL https://cli.openfaas.com | sudo sh

mkdir -p ~/functions && cd ~/functions

faas-cli new --lang python hello-python

faas-cli build -f ./hello-python.yml

docker images | grep hello-python
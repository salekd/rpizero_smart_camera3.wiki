https://github.com/openfaas/faas/blob/master/guide/asynchronous.md

You can also use the following site to setup a public endpoint for testing HTTP callbacks: https://requestb.in/

```
curl localhost:8080/async-function/faas-mobilenet -d "$(echo -n '{"image": "'; base64 50-20171111115421-01.jpg | tr -d '\n'; echo '"}')" \
-H "X-Callback-Url: https://requestb.in/14sqaoh1"
```
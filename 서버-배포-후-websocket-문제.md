Error during WebSocket handshake: Unexpected response code: 400

위와 같은 문제로 웹소켓 핸드쉐이크가 안되는 문제가 있었습니다.

배포 구조 상 Request -> NGINX -> WAS 로 request가 가는 흐름입니다.

NGINX가 요청을 받은 후 이 요청을 WAS와 통신 할 때 http 1.1을 사용하고, HTTP 로 시작하는 Upgrade 요청에 응답하도록 nginx 설정을 바꿔줘야 한다.

그래서 /etc/nginx/nginx.conf 파일에 아래와 같은 내용이 있어야 합니다.

```
location / {
              proxy_pass http://heaven;
              proxy_set_header X-Real-IP $remote_addr;
              proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
              proxy_set_header Host $http_host;
              proxy_http_version 1.1;
              proxy_set_header Upgrade $http_upgrade;
              proxy_set_header Connection "upgrade";
}
```


아래 부분이 추가된 부분입니다.

```
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

### 참고자료

- [nginx docs](https://www.nginx.com/blog/websocket-nginx/)


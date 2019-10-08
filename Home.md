Welcome to the blog wiki!

# MacOS 용 boost 의 빌드 옵션
````shell
/b2 --prefix=${HOME}/apps/boost -d2 -j3 --layout=tagged-1.66 threading=multi,single link=shared,static
````
 (주의) --layout=tagged-1.66 을 추가해 주어야만 multithread 용 라이브러리에 -mt 를 붙여서 빌드해줌.
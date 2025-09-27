# FRom is having one exception that is when you use arg has version we can pass the value dynamically
ARG version
FROM almalinux:${version:-8}
ARG course=devops
ARG name=mvvr
RUN cat /etc/*release
CMD [ "sleep","100" ]
# docker build -t <image:tag> --build-arg version=8 .
# for checking the os information --> cat /etc/*release
# for checking the kernel information --> uname -a full info
                                        # uname -r only version

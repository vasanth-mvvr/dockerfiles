FROM almalinux:9
# CMD ["ping","-c5","google.com"]     
# So in the cmd we can override it where as in the entry point it will append.
# docker run <image:tag> ping -c5 yahoo.com
# ENTRYPOINT [ "ping","-c5","google.com" ]

# Advantage of having mix of both cmd and entrypoint is We can use default as cmd and that can be overridden in the run time.
CMD ["google.com" ]
ENTRYPOINT [ "ping","-c5" ]
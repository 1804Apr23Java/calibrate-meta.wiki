## Environment
Deployed Service Location:
	http://ec2-35-171-24-66.compute-1.amazonaws.com

Port Scheme:
*         8888 (Cloud Config)
*         8761 (Eureka)
*         8765 (Zuul)
*         (Kafka)
*         (Hystrix)
*         8079 (Attempt Service)
*         8764 (Account Service)
*         8766 (Library Service)
*         8763 (Quiz Service)

Environment Variables:
    - CONFIG_HOME=http://config:8888
    - EUREKA_HOME=http://eureka:8761/eureka
    - HOSTNAME=ec2-35-171-24-66.compute-1.amazonaws.com

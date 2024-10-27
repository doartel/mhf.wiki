Here is the components global architecture
```mermaid
architecture-beta
    group ec2(logos:aws-lambda)[EC2]

    service db(logos:database)[Database] in ec2
    service disk1(logos:aws-glacier)[Storage] in ec2
    service disk2(logos:aws-s3)[Storage] in ec2
    service server(logos:aws-ec2)[Server] in ec2

    db:L -- R:server
    disk1:T -- B:server
    disk2:T -- B:db
```
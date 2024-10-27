Here is the components global architecture
```mermaid
architecture-beta
   group ec2(cloud)
   service internet(internet)
   service feeder(server)[Feeder] in ec2
   service tester(server)[Tester] in ec2
   service executor(server)[Executor] in ec2
   service checker(server)[Checker] in ec2
   service database(database)[TimeSeriesDB] in ec2
   junction junctionTopLeft
   junction junctionTopCenter
   junction junctionTopRight
   junction junctionTopRightRight
   junction junctionBottomLeft
   junction junctionBottomCenter
   junction junctionBottomRight


   junctionTopLeft:B -- T:feeder
   junctionTopLeft:R -- L:junctionTopCenter
   junctionTopCenter:T -- B:internet
   executor:T -- B:junctionTopRightRight
   junctionTopRight:L -- R:junctionTopCenter
   junctionTopRight:R -- L:junctionTopRightRight

   junctionBottomLeft:T -- B:feeder
   junctionBottomLeft:R -- L:junctionBottomCenter
   tester:B -- T:junctionBottomCenter
   checker:B -- T:junctionBottomRight
   checker:R -- L:executor
   junctionBottomCenter:R -- L:junctionBottomRight
   junctionBottomCenter:B -- T:database
```
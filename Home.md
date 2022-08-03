Port Open Request

1. We will get the request from a client for port open and port forwarding.
   1. Port Open 
        
        Open port on SG level

   2. Port forwarding

         Create a target group (most of the ports are running on HTTP, HTTPS might give the issue. try both if the client raised if it's not working)
         Go to ELB Lintners and the Rule as per the request, save and exit.
         Target might show unhealthy, it doesn't mean that port forwarding is not working.
         
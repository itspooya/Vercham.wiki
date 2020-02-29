# How to use it?

after following [installation](https://github.com/itspooya/Vercham/wiki/Install) and setting up [nodes](https://github.com/itspooya/Vercham/wiki/Setup-node) and [loadbalancer](https://github.com/itspooya/Vercham/wiki/Setup-load-balancer)

Now you can send a post request to the loadbalancer IP and get the result back
1. [Postman](https://www.postman.com/)
2. Curl Example
* ` curl --header "Content-Type: application/json"   --request POST   --data '{"text":"text to get frequency"}' "loadbalancerip/api/get_frequency"`
* Fill loadbalancer ip with ip that you set and {"text": "text to get frequency"} with text you want to get its word frequency

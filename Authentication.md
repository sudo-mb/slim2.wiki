
## First make a request to getauthtoken
http://localhost:82/slim2/public/getauthtoken

It will give token in json response as:  
    {  
         "token" : "<sometokenstringvalue>"  
    }  

## Now this token has to be send in the "Authorization" header of each request as:
This token needs to be verified in each request
Sample code for verification is written in 

http://localhost:82/slim2/public/testtoken


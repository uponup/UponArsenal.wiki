# 一、关于接电话Token过期的问题


---
==2019年12月3日(星期二) 中午12:32==

```
Dear sir，
    I'm sorry, but your answer can't make me suddenly clear.
    According to the development documents, we found this method in the delegate of PKPushRegistryDelegate， - (void) pushregistry: didReceiveIncomingPushwithPayload: forType: . 
    When the callee receives the call, we will use TwilioVoice to handle the notification in this proxy method, like this [TwilioVoice handleNotification: payload.dictionarypayload delegate: self delegatequeue: nil].
    Through log, I found that payload contain fields of the following format:

{
        aps =     {
        };
        "twi_account_sid" = ACbc74340f6edf3b168253e32b59cfe1d6;
        "twi_bridge_token" = "eyJ6aXAiOiJERUYiLCJraWQiOiJTQVNfUzMtS01TX3YxIiwiY3R5IjoidHdpbGlvLWZwYTt2PTEiLCJlbmMiOiJBMjU2R0NNIiwiYWxnIjoiZGlyIn0..f0dcT18XEThxw39B.VHWNNYekSOwGOCDE-_BMKIDjRp325S5aYZA7-cSJZKlfsOYr0JQz38aFQF0bZv2cuOtEEu26WEyJHcAF0hDqKVp9Mgw_1Sk8CduvdYayRGa_uJshQHgwxwL4tpkfE8jGoDWykjivxde5t9gK5paL8HIiLOPEMNcO3CMPetHR3d5pYgzoXer3HhX3R_rIoMeqGNDInTgQQOX4NF9cnBhV8_Uh9bJymDP1wTQNNY3ToQbBCqqNu5bsPAYZtDeaxDoNJlM0x26bcXpO-Wr3i35tZJ0S_ZQPb0dUKq1Anoo-cyTkqUfdZSsbvE7zf73ZJ8khYxEm-YwISgdzpZ-ri10c8QpqFIJwA-SRGP_WG3WrsxC7UeNV71pHyy8JpgmlvnFcbDtKLYV1Ec51gKyhmJgOLZlaHM3s1jRo8dARounaPdv_JK8ZBWnMcC8_SWvfDAypP2GhKR8wMLE-y0fr8vm6a8Tz8eLpczBMy5GFd-f72yPj4LQwTi_S-gsPrHoGQMWdEupjmaTaf36sirU8.rQ_sp6AJuGBpQL5u7s_PhQ";
        "twi_call_sid" = CAd02a62601c6aedcfe9e2169690349394;
        "twi_from" = "+14083594879";
        "twi_message_id" = RU704f86dba2fb71b772b102a25dd7d0fe;
        "twi_message_type" = "twilio.voice.call";
        "twi_to" = "client:1000000562038658";
}


I have the following questions:
    1) In the above-mentioned payload dictionary, what is the true meaning of "twi_bridge_token"?
    2) At the client of callee,  is there a problem of "Token expiration"?
    3) At the client of callee，is it necessary for the callee client to actively obtain a new access token to prevent the local cached token from expiring?
```

> Twilo回复：
```
    Sorry about the confusion here.
    The callee actually doesn't need to keep a valid token. 
    This is because you registered for push notifications using a valid token at one point.
    The incoming call includes authorization for the push notification (the bridge_token you saw in the payload). 

    Therefore, getting a refreshed token is only necessary in the case of a user trying to make an outbound call and initializing a client. 

    Let me know if you have questions!
```
---
==2019年12月2日(星期一) 下午2:17==

```
Dear sir,
     Thank you for your patience. I have another new question, as a callee, how to get the token?
     The callee client may be in a kill state, so we can't actively update the token.
```

> Twilo回复：
```
    For incoming calls, you should be registered for push notifications so that you can be alerted when the client is killed. Upon actioning on the push notification, you should request a new token and reinitialize the client.
```

---
==2019年11月28日(星期四) 上午9:30==

```
Dear sir,  
     yah！I have stored token. How to decode the token at iOS client?
```

> Twilo回复：
```
    You can decode them by following this method: https://www.shawntabrizi.com/aad/decoding-jwt-tokens/. 
    Alternatively, just don't store tokens, and then you'll never be trying to initialize the client with an old one. Hope this helps!
```

---
==2019年11月27日(星期三) 下午2:09==

```
Dear sir,  
    Yah! When the client is restarted, we will get the token. We always do that.
    However, through data analysis, we found that out of all the connection failure errors, token expiration errors accounted for as high as 75%. 
    It's confusing to me.

    We are committed to reducing the error of SDK connection failure to improve the user experience. 
    We have to ask you for help. Is there any other way to reduce the error of the token expiration？
```

> Twilo回复：
```
    Yes, one way that you can prevent these errors is by knowing the expiration of the current token and requesting a new one before 12 hours is exceeded. 
    If you're storing tokens, you could inspect and decode the token and check the exp​property to make sure it is still valid before attempting to use it. 
    Does this help? Let me know what you think!
```

---
==2019年11月26日(星期二) 上午10:16==

```
Dear sir,  
    I developed according to the demo of twilio voice. 
    The link is: https://github.com/twilio/voice-quickstart-objc#QuickStart.

    First of all, I'm sure that I've read the development documentation and I understand the meaning of accesstoken. 
    In our application, the default time for token expiration is 12 hours. The problem I have now is that token expiration accounts for 75% of the reasons for SDK connection failure.

    So my question is as follows:
    1. What are the possible reasons for the high proportion of token expiration in my application? How to solve it?
    2. If the token expires, how can the client handle it without affecting the user experience (reduce the probability of call failure)
```

> Twilo回复：
```
    The easiest way to solve this is to request a new token every time you initialize the client. 
    It sounds like you may be storing the token and trying to use it after a long time, is this possible? 
    I'd recommend that a new token and client be initialized every time they open the application. 
    Let me know what you think.
```

---
==2019年11月25日(星期一) 晚上6:53==

```
Dear sir,  
    We are using the related services of twilio voice. 
    When I was doing data analysis, I found that 75% of the twilio SDK errors were due to token expiration. It's confusing.
    I ask you for help. What are the reasons for the token expiration? I am an IOS developer.Looking forward to your letter.
```

> Twilo回复：
```
    Thanks for reaching out to us! 
    Token expiration usually relates to the Twilio Voice Client SDK. You need an access token to make and receive calls, and these tokens are only good for a short period of time. 
    You should renew tokens when they're expired, but it's okay for these messages to pop up. 
    Does this help clear things up? Let me know what you think!
```
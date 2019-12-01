# Writing code of your Custom FlexBalancer Answer.
## From simple to complicated.

First of all - let's take a look at our 'main' asynchronous function `onRequest`. It has two params: `req` (Request) and `res` Response). 

* **req** (Request) - provides you with all available information regarding requesting user.
* **res** (Response) - helps you to form specific answer.

Our types, interfaces and functions are described here: [[Custom-Answers-API|Custom-Answers-API]] 

## Check if user ip is at specific range.

First of all let's create the simpliest answer. It will check user ip and if it is at specific range - return `answer.formyiprange.net` with TTL 10. If it does not - return `answer.otherranges.net` with TTL 15.

We have user IP at our IRequest interface:

```typescript
    ...
    readonly ip: TIp;
    ...
```

So log in, proceed to FlexBalancers page, add new FlexBalancer with Custom answer, set fallback (I just made it as `fallback.mydomain.com` with TTL 10) and you will be redirected to Editing page. Flex creations and management is described at our 'Quick Start` Document - you may want to take a look at that: [[Quick Start|Quick-Start]] 

Let's set up IP ranges for specific answer:

```typescript
const ipFrom = '134.249.200.0';
const ipTo = '134.249.250.0';
```

Let's presume that our current ip is at that range, so it should be processed by custom answer.

So let's edit our 'onRequest' logic. We will use our predefined **isIpInRange(ip: TIp, startIp: TIp, endIp: TIp):boolean** function: 

```typescript
async function onRequest(req: IRequest, res: IResponse) {
    if (isIpInRange(req.ip, ipFrom, ipTo) === true) {
        res.addr = 'answer.formyiprange.net';
        res.ttl = 10;

        return res;
    }
}
```

And if IP is not at that range:

```typescript
    ...
    }
    res.addr = 'answer.otherranges.net';
    res.ttl = 15;

    return res;
}
``` 

So finally, our answer looks like:

```typescript
const ipFrom = '134.249.200.0';
const ipTo = '134.249.250.0';

async function onRequest(req: IRequest, res: IResponse) {
    if (isIpInRange(req.ip, ipFrom, ipTo) === true) {
        res.addr = 'answer.formyiprange.net';
        res.ttl = 10;

        return res;
    }
    res.addr = 'answer.otherranges.net';
    res.ttl = 15;

    return res;
}
```

Now press `Test and Publish` Button. This **is important** otherwise nothing will work.

And now when I dig my balancer with IP address inside that range, I get:
```
;; ANSWER SECTION:
testcustom.0b62ec.flexbalancer.net. 10 IN CNAME answer.formyiprange.net.
```

and if I am using another IP that does not fit predefined range I get
```
;; ANSWER SECTION:
testcustom.0b62ec.flexbalancer.net. 15 IN CNAME answer.otherranges.net.
```

Pretty simple, isn't it?


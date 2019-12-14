# Advanced Use Cases
1. [Basic Structure.](#basic-structure)
2. [Use Cases:](#use-cases)
    * [Case 1: Optimal Round Trip Time with Sonar Availability.](#case1)
    * [Case 2: Performance with Penalty and Availability.](#case2)
    * [Case 3: Performance-based with Preferred Markets Weights.](#case3)

# Basic Structure <a name="basic-structure"></a>
In fact, a Custom Answer Configuration structure does not have any strict rules. Below, we just describe the structure, that, in our opinion, is the best one for a Custom Answer Script. So feel free to use your own approach, experiment and invent.

A typical Custom Answer has three 'sections':

```typescript
// configuration
const configuration = {
    ...
};
// functions
const someFunction = () => ... ;
...
function anotherFunction() {
...
};
...
// onRequest
function onRequest(req: IRequest, res: IResponse) {
   ...
};
```

* **configuration** - here you define a `configuration` object, it can define providers with some properties, useful sets of data, default properties etc. For example:
```typescript
const configuration = {
    providers: [
        {
            providerName: ('belugacdn' as TCDNProvider), // CDN Provider alias
            cname: 'www.foo.com', // cname to pick as a result
            padding: 0, //  additional bonus or penalty
            countries: (['UA'] as TCountry[]) // countries to apply additional rules
        },
        {
            providerName: ('ovh-cdn' as TCDNProvider),
            cname: 'www.bar.com', // in most cases it is your Answer
            padding: 0,
            continents: (['NA', 'EU'] as TContinent[]) // to apply additional rules
        },
        {
            providerName: ('cloudflare' as TCDNProvider),
            cname: 'www.baz.com',
            padding: 0,
            asns: [12345, 54321] // ASN Numbers to apply additional rules
        },
        {
            providerName: ('fastly'  as TCDNProvider),
            cname: 'www.foo-bar.com',
            padding: 0,
            except_countries: (['CN'] as TCountry[]) // Exception for rules
        },
        {
            providerName: ('some-expensive-cdn'  as TCDNProvider), // example!
            cname: 'www.expensiveanswer.com',
            padding: 100, // the penalty - will show what is it for below
            except_countries: (['CN'] as TCountry[]) // Exception for rules
        },
        ...
        {
            providerName: ('does-not-exist'  as TCDNProvider)
            whatever: 'some value', // 
            you: ['Y','O','U'],
            want_to_have: 1000,
            here: { here: 'now' }
        }
    ],
    defaultTtl: 20, // The DNS TTL to be applied to DNS responses in seconds.
    geoDefault: false,
    asnOverride: false, // Set to `true` to enable the asn override feature
    defaultProvider: ('fastly' as TCDNProvider),
    ...
    nyNiceProperty: 'anything'
    ...
}
``` 
* **functions** - if you need additional funcs- that is the right place to put those:
```typescript
/**
 * Pick index of lowest number in array of numbers
 */
const getLowest = (array: number[]): number => array.indexOf(Math.min(...array));
...
```
* **onRequest** - `Main` Custom Answers function we operate with.
```typescript
function onRequest(req: IRequest, res: IResponse) {
    let resultAnswer;
    // Logic goes here
    ...
    // Prepare response
    res.setAddr(resultAnswer ? resultAnswer : defaultAnswer);
    res.setTTL(defaultTtl);
    return;
}
``` 
That's it! As we have mentioned, feel free to implement your own structure and solutions. The only **the must** is  `onRequest(req: IRequest, res: IResponse)` (Main function) usage.

# Use Cases: <a name="use-cases"></a> 
## Case 1: Optimal Round Trip Time with Sonar Availability. <a name="case1"></a>

The Case: we have the bunch of answers, that are inspected by our previously created [Monitors](https://panel.perfops.net). 
We need to get answer that has:
* Corresponding Monitor, that is online, 
* CDN provider availability higher than 90%
* the best CDN provider performance. 

In case of all monitors are down it should simply return a random answer. And if all CDN uptimes are 'poor' it should 'fall back' with the answer that has the worst provider performance.

Let's create our `configuration` object:
```typescript
const configuration = {
    /** List of  providers configuration*/
    providers: [
        {
            name: ('jsdelivr-cdn' as TCDNProvider), // CDN Provider alias to work with
            monitorId: (301 as TMonitor), // Monitor ID which is created by user to monitor hostname
            cname: 'www.foo.com' // cname to pick as a result
        },
        {
            name: ('cloudflare' as TCDNProvider),
            monitorId: (302 as TMonitor),
            cname: 'www.bar.com'
        },
        {
            name: ('google-cloud-cdn' as TCDNProvider),
            monitorId: (303 as TMonitor),
            cname: 'www.baz.com'
        }
    ],
    defaultTtl: 20, // The DNS TTL to be applied to DNS responses in seconds.
    availabilityThreshold: 90 // Board value for providers to compare with
};
```
We take our Monitors IDs `monitorId: (302 as TMonitor),` from [PerfOps Panel Monitors Page](https://panel-perfops-net-release.herokuapp.com/monitors) and defined availability threshold to 90 (percent).

Now, let's fill in `functions` block with the set of functions that determine highest and lowest values for arrays and properties. Notice that that functions are pretty useful and can be added to other scripts if you use `configuration` approach described above.
```typescript
/**
 * Returns index of highest number in array
 */
const getHighest = (array: number[]): number => array.indexOf(Math.max(...array));
/**
 * Pick item which highest value in property
 */
const getHighestByProperty = <T>(array: T[], property):T => array[getHighest(array.map(item => item[property]))];
/**
 * Returns index of lowest number in array
 */
const getLowest = (array: number[]): number => array.indexOf(Math.min(...array));
/**
 * Pick item which lowest value in property
 */
const getLowestByProperty = <T>(array: T[], property):T => array[getLowest(array.map(item => item[property]))];
```
Let's parse the configuration and get providers with monitors online:
```typescript
    const { providers, defaultTtl, availabilityThreshold } = configuration;
    // Filter providers by monitor, check it's state to be 'UP'
    const monitorFilteredProviders = providers.filter(
        (provider) => isMonitorOnline(provider.monitorId)
    );
```
Well... bad thing happened and all our monitors are down. We can't determine the best availabilities so let's simply return a random answer from our list:
```typescript
    // If all monitors are 'DOWN' state, choose random provider.
    if (monitorFilteredProviders.length === 0) {
        res.setAddr(providers[Math.floor(Math.random() * providers.length)].cname);
        res.setTTL(defaultTtl);
        return;
    }
```
If everything is fine and we have monitored results - let's keep only those CDN providers that have availability more than 90 percents:
```typescript
    // Filter from result. Choose providers that have 'UPTIME' value more that threshold.
    const availableFilteredProviders = monitorFilteredProviders.filter(
        (provider) => fetchCdnRumUptime(provider.name) > availabilityThreshold
    );
```
Everything is perfect, we have CDN providers with good uptime, let's analyze their performance data and return the one with the lowest performance value as the answer. Remember - [the lower 'performance' value - the better](https://www.cdnperf.com/) - it represents value based on response time, so yes- we need the lowest one.
```typescript
    // If list filter result is not empty
    if (availableFilteredProviders.length) {
        // Create array map with performance data for each providers left in result
        const perfProvidersData = availableFilteredProviders.map(
            (provider) => ({
                provider,
                perf: fetchCdnRumPerformance(provider.name)
            })
        );
        // Return as a result Object with defaultTtl and take providers from array with lowest performance value
        res.setAddr(getLowestByProperty(perfProvidersData, 'perf').provider.cname);
        res.setTTL(defaultTtl);
        return;
    }
```
In case we have CDN availability lower than our threshold - let's simply return the answer with the worst performance as `fallback`:
```typescript
// Fallback. Create array map with performance data for each providers from original list
    const perfProvidersData = providers.map(
        (provider) => ({
            provider,
            perf: fetchCdnRumPerformance(provider.name)
        })
    );
    // Return as a result Object with defaultTtl and take providers from array with highest performance value
    res.setAddr(getHighestByProperty(perfProvidersData, 'perf').provider.cname);
    res.setTTL(defaultTtl);
    return;
```
That's it!
**Here is our final script code:**
```typescript
const configuration = {
    /** List of  providers configuration*/
    providers: [
        {
            name: ('jsdelivr-cdn' as TCDNProvider), // CDN Provider alias to work with
            monitorId: (301 as TMonitor), // Monitor ID which is created by user to monitor hostname
            cname: 'www.foo.com' // cname to pick as a result
        },
        {
            name: ('cloudflare' as TCDNProvider),
            monitorId: (302 as TMonitor),
            cname: 'www.bar.com'
        },
        {
            name: ('google-cloud-cdn' as TCDNProvider),
            monitorId: (303 as TMonitor),
            cname: 'www.baz.com'
        }
    ],
    defaultTtl: 20, // The DNS TTL to be applied to DNS responses in seconds.
    availabilityThreshold: 90 // Board value for providers to compare with
};
/**
 * Returns index of highest number in array
 */
const getHighest = (array: number[]): number => array.indexOf(Math.max(...array));
/**
 * Pick item which highest value in property
 */
const getHighestByProperty = <T>(array: T[], property):T => array[getHighest(array.map(item => item[property]))];
/**
 * Returns index of lowest number in array
 */
const getLowest = (array: number[]): number => array.indexOf(Math.min(...array));
/**
 * Pick item which lowest value in property
 */
const getLowestByProperty = <T>(array: T[], property):T => array[getLowest(array.map(item => item[property]))];

function onRequest(req: IRequest, res: IResponse) {
    const { providers, defaultTtl, availabilityThreshold } = configuration;
    // Filter providers by monitor, check it's state to be 'UP'
    const monitorFilteredProviders = providers.filter(
        (provider) => isMonitorOnline(provider.monitorId)
    );
    // If all monitors are 'DOWN' state, choose random provider.
    if (monitorFilteredProviders.length === 0) {
        res.setAddr(providers[Math.floor(Math.random() * providers.length)].cname);
        res.setTTL(defaultTtl);
        return;
    }
    // Filter from result. Choose providers that have 'UPTIME' value more that threshold.
    const availableFilteredProviders = monitorFilteredProviders.filter(
        (provider) => fetchCdnRumUptime(provider.name) > availabilityThreshold
    );
    // If list filter result is not empty
    if (availableFilteredProviders.length) {
        // Create array map with performance data for each providers left in result
        const perfProvidersData = availableFilteredProviders.map(
            (provider) => ({
                provider,
                perf: fetchCdnRumPerformance(provider.name)
            })
        );
        // Return as a result Object with defaultTtl and take providers from array with lowest performance value
        res.setAddr(getLowestByProperty(perfProvidersData, 'perf').provider.cname);
        res.setTTL(defaultTtl);
        return;
    }

    // Fallback. Create array map with performance data for each providers from original list
    const perfProvidersData = providers.map(
        (provider) => ({
            provider,
            perf: fetchCdnRumPerformance(provider.name)
        })
    );
    // Return as a result Object with defaultTtl and take providers from array with highest performance value
    res.setAddr(getHighestByProperty(perfProvidersData, 'perf').provider.cname);
    res.setTTL(defaultTtl);
    return;
}
```
## Case 2: Performance with Penalty and Availability. <a name="case2"></a>
```typescript
const configuration = {
    // List of providers we are interested in
    // `name` must be one of the valid provider aliases from TCDNProvider type
    providers: [
        {
            name: 'jsdelivr-cdn' as TCDNProvider,
            cname: 'www.foo.com',
            padding: 0,
            ttl: 20, // We can provide different TTL for different providers
        },
        {
            name: 'akamai' as TCDNProvider,
            cname: 'www.bar.com',
            padding: 0,
        },
        {
            name: 'cloudflare' as TCDNProvider,
            cname: 'www.baz.com',
            padding: 5,
        }
    ],

    // Default provider which will be chosen if no suitable providers will be found.
    defaultProvider: 'jsdelivr-cdn',

    // The TTL to be set when the application chooses a provider.
    defaultTtl: 30,

    // Minimum threshold under which provider will be considered unavailable
    availabilityThreshold: 97,
};

/**
 * Returns index of lowest number in array
 */
const getLowest = (array: number[]): number => array.indexOf(Math.min(...array));
/**
 * Pick item with lowest value in property
 */
const getLowestByProperty = <T>(array: T[], property):T => array[getLowest(array.map(item => item[property]))];

function onRequest(req: IRequest, res: IResponse) {
    const {availabilityThreshold, defaultProvider, providers, defaultTtl} = configuration;
    let decision;

    // Filter by availability threshold
    const availableProviders = providers.filter(
        (provider) => (req.location.country ?
            fetchCdnRumUptime(provider.name, 'country', req.location.country) :
            fetchCdnRumUptime(provider.name)) > availabilityThreshold);

    // Get performance and apply paddings for available providers
    const providersPerformance = availableProviders.map(
        (provider) => ({
            provider,
            performance: req.location.country ?
                // Get performance for country if we know it
                fetchCdnRumPerformance(provider.name, 'country', req.location.country) + provider.padding :
                // Get global performance instead
                fetchCdnRumPerformance(provider.name) + provider.padding
        })
    );

    // If we have a providers to choose from - choose one with the best performance
    if (providersPerformance.length) {
        decision = getLowestByProperty(providersPerformance, 'performance').provider;
        res.setAddr(decision.cname);
        res.setTTL(decision.ttl ? decision.ttl : defaultTtl);
        return;
    }

    // No available providers - return default
    decision = providers.find(provider => provider.name === defaultProvider);

    // Prepare response
    res.setAddr(decision.cname);
    res.setTTL(decision.ttl ? decision.ttl : defaultTtl);
    return;
}
```
## Case 3: Performance-based with Preferred Markets Weights. <a name="case3"></a>
```typescript
const configuration = {
    /** List of providers configuration */
    providers: [
        {
            name: ('custom_defined_measured_cdn' as TCDNProvider),// CDN Provider alias to work with
            cname: 'www.custom-cdn.com',// cname to pick as a result
            preferredMarkets: {
                'EU': 1.00,
                'NA': 1.00,
                'SA': 1.00,
                'AF': 1.00,
                'AS': 1.00,
                'OC': 1.00,
            }
        },
        {
            name: ('stackpath-cdn' as TCDNProvider),
            cname: 'www.foo.com',
            preferredMarkets: {
                'EU': 1.30,
                'NA': 1.00,
                'SA': 0.01,
                'AF': 1.00,
                'AS': 1.20,
                'OC': 1.00,
            }
        },
        {
            name: ('stackpath-cdn' as TCDNProvider),
            cname: 'www.bar.com',
            preferredMarkets: {
                'EU': 0.75,
                'NA': 0.75,
                'SA': 0.50,
                'AF': 0.75,
                'AS': 0.50,
                'OC': 0.75,
            }
        },
        {
            name: ('verizon-edgecast-cdn' as TCDNProvider),
            cname: 'www.baz.com',
            preferredMarkets: {
                'EU': 1.00,
                'NA': 1.10,
                'SA': 1.20,
                'AF': 1.00,
                'AS': 1.20,
                'OC': 1.00,
            }
        },
    ],
    profiles: <any>{
        'rtt': 1.9, // rtt (Round Trip Time) Use for small files,
        'std': 1.25, // std (Standard) Combination of RTT and TRP
        'trp': 0.5 // trp (Throughput) Use for large (> 100kb) files
    },
    defaultProfile: 'rtt',
    defaultTtl: 300, // The DNS TTL to be applied to DNS responses in seconds.
    availabilityThreshold: 80 // Board value for providers 'Uptime' to compare with
};

/**
 * Generates rank by performance data
 */
function rankPlatforms(cdnPerformanceData) {
    // Get array of all providers and rtt in milliseconds
    // for each one.
    const maxPoints = 1000;
    const min = Math.min(...cdnPerformanceData.map((item) => item.perf));
    const {  profiles, defaultProfile } = configuration;

    // Score is not based on the range, so I don't expect scores of 0 (which makes the weights in the next step more effective)
    // For RTT
    // 1000 for min, x for max
    return cdnPerformanceData.map((provider): number => {
        if (provider.perf <= 0) {
            return 0;
        }
        const flooredPoints = Math.floor((min / provider.perf) * maxPoints);
        return flooredPoints * profiles[defaultProfile];
    });
}

/**
 * Calculate Total Score from given score and data
 */
function calculateTotalScore(
    cdnPerformanceData,
    scores: number[],
    continent?: TContinent,
): number[] {
    return cdnPerformanceData.map((provider, index) => {
        let totalScore = scores[index];

        // apply pricing penalties / boosts for (non) EU/NA traffic
        if (continent && provider.provider.preferredMarkets[continent]) {
            totalScore *= provider.provider.preferredMarkets[continent];
        }

        return totalScore;
    });
}

/**
 * Pick highest value from given array of numbers
 */
const getHighest = (array: number[]): number => array.indexOf(Math.max(...array));
/**
 * Pick random element from given array of type
 */
const getRandom = <T>(items:T[]):T =>  items[Math.floor(Math.random() * items.length)];

function onRequest(request: IRequest, response: IResponse) {
    const { providers, defaultTtl, availabilityThreshold } = configuration;
    const { continent } = request.location;

    // Filter providers by uptime more the
    const availableProviders = providers.filter(
        (provider) =>
            (continent &&
                fetchCdnRumUptime(provider.name, 'continent', continent) ||
                fetchCdnRumUptime(provider.name)) > availabilityThreshold // uptime data for 10 minutes
    );

    // Return random provider from available.
    if (!availableProviders.length) { // availableProviders
        response.setAddr(getRandom(providers).cname);
        response.setTTL(defaultTtl);
        return;
    }

    // Else create array with performance data for each provider
    const cdnPerformanceData = availableProviders.map(
        (provider) => ({
            provider,
            perf:
                continent &&
                fetchCdnRumPerformance(provider.name, 'continent', continent) ||
                fetchCdnRumPerformance(provider.name)
        })
    );

    // Calculate total score by
    const totalScores = calculateTotalScore(
        cdnPerformanceData,
        rankPlatforms(cdnPerformanceData),
        request.location.continent
    );

    // Return as default, provider with highest score
    response.setAddr(cdnPerformanceData[getHighest(totalScores)].provider.cname);
    response.setTTL(defaultTtl);
    return;
}
```
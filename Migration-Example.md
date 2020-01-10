# IN PROGRESS
## Case 5: The Performance-Based Answer with Preferred Market Weights

The Case: we have a set of answers with CDN providers. Each provider in our set has special `weigth` number for every continent, that determines the location preferences for that particular provider. For example, we want the users from Europe get preferred (so appear more oftenly) answer from `CDN provider 1`, and users from South America should preferrably get answer from `CDN Provider 2`.

So first we should determine the continent and then select the answer based on that `preferredMarket` value, that we implement in our `configuration` section:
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
```
Notice that we have three types of profile, the values represent `ratio` that we use for the platroms ranking. In our example we will use Round Trip Time based set as the default profile.

Now let's prepare the function for platforms ranking. We will find the best CDN performance (minimal), and calculate rank based on formula `floor((best_performance / current_cdn_performance) * 1000) * profile_ratio`:
```typescript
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

```
And total score formula that will use preferredMarket value for particular continent:
```typescript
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
```
We will also add our common `getHighest` and `getRandom` functions.
```typescript
/**
 * Pick highest value from given array of numbers
 */
const getHighest = (array: number[]): number => array.indexOf(Math.max(...array));
/**
 * Pick random element from given array of type
 */
const getRandom = <T>(items:T[]):T =>  items[Math.floor(Math.random() * items.length)];
```

Now, our logic. First let's parse our configuration, get the user location and filter all providers, removing those with no continent and 'bad' uptime:
```typescript
    const { providers, defaultTtl, availabilityThreshold } = configuration;
    const { continent } = request.location;

    // Filter providers by uptime more the
    const availableProviders = providers.filter(
        (provider) =>
            (continent &&
                fetchCdnRumUptime(provider.name, 'continent', continent) ||
                fetchCdnRumUptime(provider.name)) > availabilityThreshold // uptime data for 60 minutes
    );
```  
If they are all 'bad' - let's pick a random one as an answer:
```typescript
    // Return random provider from available.
    if (!availableProviders.length) { // availableProviders
        response.setAddr(getRandom(providers).cname);
        response.setTTL(defaultTtl);
        return;
    }
```
If we have the array of providers - let's get performances for the every available provider:
```typescript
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
```
And use our Total Score function to get score per provider:
```typescript
    // Calculate total score by
    const totalScores = calculateTotalScore(
        cdnPerformanceData,
        rankPlatforms(cdnPerformanceData),
        request.location.continent
    );
```
And finally - return the best one:
```typescript
    // Return as default, provider with highest score
    response.setAddr(cdnPerformanceData[getHighest(totalScores)].provider.cname);
    response.setTTL(defaultTtl);
    return;
```
Here we go. **Our script looks like**:
```typescript
// Main configuration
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
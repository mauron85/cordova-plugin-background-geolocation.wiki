# Android providers

## Which provider should I use?

### ANDROID_DISTANCE_FILTER provider

This is classic provider, originally from cristocracy. It's best to use this one as background location provider. It is using Stationary API and elastic distance filter to achieve optimal battery and data usage.


### ANDROID_FUSED_LOCATION provider

This one is best to use as foreground location provider (but works in background as well). For example, if you want to show user position on the map. It is direct alternative to w3c ```window.navigator.watchPosition```, but you're in control how often should updates be polled from GPS. Slower updates means lower battery consumption. You can adjust position update interval by settings options ```interval``` and ```fastestInterval```. Option ```fastestInterval``` is used, when there are other apps asking for positions. In that case your app can be updated more often and ```fastestInterval``` is the upper limit of how fast can your app process location updates.

Example: interval set to 30s and fastestInterval to 5s.
![Example: interval set to 30s and fastestInterval to 5s.](https://github.com/mauron85/cordova-plugin-background-geolocation/blob/master/fused-location-interval-30-fastest-5.png)

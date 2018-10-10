When not properly implemented cancel tokens can lead erratic behavior when, while waiting for an API call response to complete, the user changes the filters values and the loading just stops, without noticeable warnings.
This is usually because the cancelable token that calls the cancel() method is not unique to each load() call. So, when cancel() is called all of the loading processed will be stopped.

To avoid this each load must have its own token.
Here is a quick example of how to migrate from the legacy way:
``` javascript
// Legacy
load () {
    ...
    ...

    this.cancelSource = this.CancelToken.source()
    axios.get(url,{
        cancelToken: this.cancelSource.token
    }).then(response => {

        ...
    }
    ).catch(error => {
        ...
    })
}
```
And the improved way:
```javascript
import {commonApiCalls} from '<path to mixins>commonApiCalls.js'

...
...
mixins: [commonApiCalls],
...
...

load () {
    if (this.cancelSource) {
        this.cancelSource.cancel()
    }
    ...
    ...

    const request = this.cancelableAxiosGet(process.env.API_BASE_URL + url)
    this.cancelSource = request.source
    request.promise.then(response => {

	    ...
	}
    ).catch(error => {
	    ...
	})
}
```
Looks very similar, but now each `API` call will have their own cancel token, and will not cancel each other out.
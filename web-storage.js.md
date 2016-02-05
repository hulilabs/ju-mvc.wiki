Wrapper library that exposes an API to interact with the browser local storage and falls back on cookies.


## Content

* [API](#api)
* [Storage Event](#storage-event)
  * [How to listen the event?](#how-to-listen-the-event)
  * [Event Handler](#event-handler)

## API:

```javascript
/** constructor */

var opts = {
  useCookie : true, // Optional, default : false, - force the use of cookies instead of web storage 
  fireStorageEvent : true //Optional, default : true, - activates the listener of storage event
}

var webStorage = new WebStorage(opts);

//or singleton instance

var webStorage = WebStorage.getInst(opts);


/**
 * Sets the item in the storage
 * @param {String} key - A String containing the name of the key you want to create/update.
 * @param {String} value - A DOMString containing the value you want to give the key you are creating/updating.
 */

webStorage.setItem(key, value);


/**
 * Gets the item from the storage
 * @param {String} key - A String containing the name of the key you want to create/update.
 * @return {String} value for the given key
 */

webStorage.getItem(key);


/**
 * Removes the item from the storage
 * @param {String} key - A String containing the name of the key you want to create/update.
 */

webStorage.removeItem(key);


/***
 * Check if localStorage is natively supported
 * @returns {Boolean}
 */

webStorage.getIsLocalStorageAvailable();


/**
 * Indicates if the library is using native localStorage(true) or false if is using cookies
 * @returns {Boolean}
 */

webStorage.isNativeSupport();


/**
 * Clear local storage data
 */

webStorage.deleteLocalStorage()
```

## Storage Event

Basically the library triggers an event when a localStorage value is modified, uses the [browser storage event](https://developer.mozilla.org/en-US/docs/Web/Events/storage)

**Is really important** to mention that this event is triggered only on the windows/tabs that didn't modified the storage, it means, that is not triggered on the tab that modified it.


### How to listen the event?

``` javascript

webStorage.on(WebStorage.EV.STORAGE_EVENT, eventHandler);

```

### Event handler

Receives as a parameter the [browser storage event](https://developer.mozilla.org/en-US/docs/Web/Events/storage)

``` javascript

function eventHandler(event){

}

```
### Purpose
How to juggle multiple backends at the same time: the **epiVerse scenario**.
### Multiple deployments
So far we've been testing individual methods with the default ```dona``` module. This describes the basic use to engage a single deployment. A more generic use would require the ability simultaneously engage multiple epiDonate deployments. That functionality is supported by epiDonate SDK as the prototypal class ```deployment```.

```javascript
deployment = (await import('https://episphere.github.io/donate/methods.js')).deployment
```
In environments where ```dona``` was already loaded, such as in the popular script tag loading route discussed in the [companion observable notebook](https://observablehq.com/@episphere/donate), the prototypal class can be called simply as 

```javascript
deployment = dona.deployment
```

To make sure this dual ability of JS modules to hold methods but also functional prototypes (i.e. to treat prototypes as methods), the code playground in the landing page reminds us that ```dona``` is a module:

```javascript
import('https://episphere.github.io/donate/methods.js').then(mod=>{
  //
  //single backend as a module
  //
  dona=mod;  // <-- dona's methods are the module's
  dona.setUrl("https://donate.jonasalmeida.repl.co");
  console.log('single default deployment',dona);
  //
  //multiple backends with prototypal object
  //
  d1 = new mod.deployment("https://donate.jonasalmeida.repl.co") // <-- connecting to an individual instance of a epiDonate deployment
  d2 = new mod.deployment("https://epidonate.jonasalmeida.repl.co")
  d1.get('7QdxBHLJyeK5NGYqszEkyc61ztGWV3xO').then(x=>console.log('donation at deployment #1',x))
  d2.get('7QdxBHLJyeK5NGYqszEkyc61ztGWV3xO').then(x=>console.log('donation not at deployment #1',x))
})
``` 
A direct inspection of [corresponding module code](https://github.com/episphere/donate/blob/main/methods.js#L80) will make this clear: the prototypal methods call the module methods.

### Async is simplest

The asynchronous module call will prove itself to lead to the simplest formulation:

```javascript
d3 = new (await import('https://episphere.github.io/donate/methods.js')).deployment("https://epidonate.jonasalmeida.repl.co")
```
The claim that d3 is an independent instance of deployment can be confirmed by checking

```javascript
d3.serviceUrl
```

### Example
Webcast recording of how the [Web as a (governed) data (donation) space](https://www.morganclaypool.com/doi/abs/10.2200/S00334ED1V01Y201102WBE001) is enabled by epiSphere. Note also simplification in the serialization of the response by instance methods: "json" is the default instead of plain text

[![](https://img.youtube.com/vi/ojKQmVPIN6c/0.jpg)](https://youtu.be/ojKQmVPIN6c)







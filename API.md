### Web computing

Data donors will almost invariably make their contributions via mobile devices or other personal machines. This explains why this documentation describes an SDK written in JavaScript. Furthermore, being the native language of the Web it does not create any limitation to the use of the same methods from other languages. Indeed the expectation is that, for example, analysts will be engaging epiDonate backends from their own methods, written for their own favorite analytical environment, like RStudio, or Jupyter Notebooks. Instead of creating multiple versions of the same SDK in different languages, the focus will be put here on the API composition that any language can consume as a URL call. The extraction of the URL composed by any of the epiDonate methods is detailed in the section below, and demonstrated in the webcast at the end. 

### Swagger
For the Swagger document see https://episphere.github.io/donate/api. 

### URL composition

As demonstrated in the webcast below, the modern Web browser comes with a complete suite of [DevTools](https://developer.chrome.com/docs/devtools/overview) which can be used to inspect the exact URL call by any epiDonate SDK method. Specifically, for each of the many examples used in the tutorial, opening the [network tab](https://developer.chrome.com/docs/devtools/network/), will allow the inspection of the underlying URL composition. The response to the same URL can be retrieved from your preferred programming language and analytical environment.

After visualizing the example webcast further below, right-click on the individual network tab calls, under "copy", for the option that best matches your programming environment. For the Linux command like reference pick "cURL":

![](https://episphere.github.io/donate/urlCompose.png)

### Example

[![](https://img.youtube.com/vi/ZCSYL42tzgc/0.jpg)](https://youtu.be/ZCSYL42tzgc)
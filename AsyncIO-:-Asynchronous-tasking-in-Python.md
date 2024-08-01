# AsyncIO : Asynchronous tasking in Python

## Reference

[YouTube : AsyncIO and the Event Loop Explained](https://www.youtube.com/watch?v=RIVcqT2OGPA) 
[YouTube : Python Threading Explained in 8 Minutes](https://www.youtube.com/watch?v=A_Z1lgZLSNc)


## Introduction

AsyncIO provides a way to implement concurency operations within Python. The AsyncIO mechanism relies on an Event-Loop that gathers operations to execute and dispatch their execution within a single thread.

## Event Loop

IN the older version of Python, the access to an event loop has to be explicit : creation, interaction and close. On the modern Python, they introducted `async` keyword to specify that the function (or method) will be executed in the context of an event loop. 

## Usage
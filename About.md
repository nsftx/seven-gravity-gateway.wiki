# 1. About

This documentation explains usage and concept behind Gravity Gateway(in further text GG). This document is intended for developers who want to integrate web apps through iframe.

# 2. Introduction

GG is component which serves for communication between parent frame and iframe. It also handles automatic iframe resize of width and height. GG provides next set of features which will be discussed later in document:


  - Automatic height and width resizing of an iframe content
  - Message exchange between frames using pub/sub pattern
  - Multiple iframe nesting
  - Event dispatching between frames
  - Allows Slave script integration with Web Worker script
  - Optional domain authentication for security

## 2.1. Technology

Technology used behind GG is browsers `window.postMessage()` api for safe cross and same origin communication. 

## 2.2. Installation

Package can be installed via npm:

`npm install @nsoft/seven-gravity-gateway --save`

This command will install the whole package in `node_modules`.

GG consists of 2 modules: Master and Slave module. Master module is intended for frames which will integrate 3rd party product via iframe. Slave module is intended for applications which will be integrated in some 3rd party frame. 

## 2.3. In browser use

Modules are exposed as UMD modules which we can be required as CommonJS or AMD modules, or simply injecting the script in HTML and using the global reference. Script is available over `nsoft.cdn` and it is public.

**Master gateway:**

```
lang=javascript
var Gateway = window.gravity.gateway.master;
```
**Slave gateway:**

```
lang=javascript
var Gateway = window.gravity.gateway.slave;
```

## 2.4. As node module

To load both modules:
```
lang=javascript
import Gateway from '@nsoft/seven-gravity-gateway';
```

Result with be object with `master` and `slave` properties

We can load separately `master` or `slave` module by requiring:

For master:
```
lang=javascript
import Gateway from '@nsoft/seven-gravity-gateway/master';
```
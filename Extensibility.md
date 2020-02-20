# Everything is Extensible
Everything in Trapize can be extended, implemented, and injected. Trapize uses dependency injection from Inversify, and public interfaces for the injected values. This means, all you need is a way make your own bindings to the Trapize symbols. This is where the `IAppConfig` comes in with its `IModule` members and their `IAssembly` members.

## Assembly, that doesn't sound very Typescripty
True. An assembly is just the name we chose for the way you tell Trapize how to bind the constructors, constants, functions etc that make Trapize, and your application, run. In this way it is much like telling a compiler which assemblies to include during build. This is handled at runtime, so the similarities end there.

## Ok, so what is an IAssembly?
An `IAssembly` is an object that tells the AssemblyResolver how to find, and how to bind, the item in the assembly. For constructors, which is how most of Trapize is setup, you just have to define the `type` and the `injectAs` for the assembly. This will bind the constructor to that symbol or string. For example: `{type: MyApplication, injectAs: Core.IApplication}` is an assmebly to bind your `MyApplication` class to the Core.IApplication symbol. In this case, Trapize will get an instance of this class to run as its main application. Its really that easy, simply implement the interface, and inject using an assembly in the app config!

## IAppConfig
Trapize aims to provide an interface to be fully extensible. This is achieved through the `IAppConfig` and the `IModules` and their `IAssembly` members. 

For example, your application may choose to use the standard, built in `UniqueService` for generating a unique Id for a request. Your AppConfig would then contain something like this:
```javascript
import { UniqueService, Core } from '@trapize/core';

export const AppConfig = {
   modules: [
      {
         name: 'Core',
         assemblies: [
            {type: UniqueService, injectAs: Core.IUniqueService, scope: 'SINGLETON'}
            //...
         ]
      }
   ]
};
```

In the same module, you might write your own Logger Channels that you want the logger to log to.

```javascript
import { UniqueService, Core, Logger } from '@trapize/core';
import { MyLoggerChannel } from './my.logger.channel';

export const AppConfig = {
   modules: [
      {
         name: 'Core',
         assemblies: [
            {type: UniqueService, injectAs: Core.IUniqueService, scope: 'SINGLETON'}
            //...
         ],
         modules: [
            {
               name: 'Monitor',
               assemblies: [
                  {type: Logger, injectAs: Core.Monitor.ILogger, scope: 'SINGLETON'},
                  {type: MyLoggerChannel, injectAs: Core.Monitor.LogChannels}
               ]
            }
         ]
      }
   ]
};
```
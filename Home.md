English | [日本語](ホーム)

***

## What is unique about BTKInjector?
If you're familir with DI, you may think that DI container will create object, and inject dependencies. BTKInjector does not do either of them. Instead, BTKInjector helps you create object with dependencies.

## Proxy -> Provider -> Instance
![Diagram](https://raw.githubusercontent.com/tomohisaota/BTKInjector/develop/Documents/diagram.png)

Let's say you have ProtocolA and ProtocolB depending each other. You can write provider block as follow.

```objc:Example
 [mInjector bindProtocol:@protocol(ProtocolA)
                toProviderBlock:^id(id<BTKInjector> i) {
                    ProtocolAImpl *o = [ProtocolAImpl new];
                    o.protocolB = [i proxyFor:@protocol(ProtocolB)];
                    o.protocolC = [i proxyFor:@protocol(ProtocolC)];
                    return o;
                }];
 [mInjector bindProtocol:@protocol(ProtocolB)
                toProviderBlock:^id(id<BTKInjector> i) {
                    return [[ProtocolBImpl alloc]initWithProtocolA:[i proxyFor:@protocol(ProtocolA)]];
                }];
 [mInjector bindProtocol:@protocol(ProtocolC)
                toProviderBlock:^id(id<BTKInjector> i) {
                    return [[ProtocolCImpl alloc]initWithProtocolA:[i proxyFor:@protocol(ProtocolA)]];
                }];
```
It is hard to build those object because of chicken or egg problem. But BTKInjector solves the problem by injecting lazy loading proxy object. Injected proxy does not load dependency until necessary, but acts just like instance.

Injector and Proxy are carefully designed to support **multi-threading environment without any lock.**

## Interfaces
Protocol defintion is self-explaining.

```objc:BTKInjector.h
@protocol BTKInjector <NSObject>

- (id) proxyFor : (Protocol *)protocol;

@end
```

```objc:BTKMutableInjector.
@protocol BTKMutableInjector <BTKInjector>

- (void) bindProtocol : (Protocol *)protocol
      toProviderBlock : (id(^)(id<BTKInjector> injector))getBlock;

- (void) bindProtocol : (Protocol *)protocol
         forceConform : (BOOL) forceConform
      toProviderBlock : (id(^)(id<BTKInjector> injector))getBlock;

@end
```

```objc:BTKGlobalInjector.h
@interface BTKGlobalInjector : NSObject

+ (id<BTKInjector>) get;

+ (void) setupGlobalInjector : (void(^)(id<BTKMutableInjector> mInjector))initBlock;

+ (void) removeGlobalInjector;

+ (id<BTKInjector>) injectorWithBlock : (void(^)(id<BTKMutableInjector> mInjector))initBlock;

@end
```

## Global injector
Just like other DI containers, you can setup global injector as entry point.

```objc
    [BTKGlobalInjector setupGlobalInjector:^(id<BTKMutableInjector> mInjector) {
        [mInjector bindProtocol:@protocol(BTKTestProtocol1)
                toProviderBlock:^id(id<BTKInjector> i) {
                    BTKTestProtocol1Impl *o = [BTKTestProtocol1Impl new];
                    o.protocol2Provider = [i proxyFor:@protocol(BTKTestProtocol2)];
                    return o;
                }];
    }];
```

## Factory
Factory is just a singleton instace to create new instances. You can inject the injector so that factory instance can load any dependency.
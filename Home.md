## 1、@synthesize 和 @dynamic
1、@property有两个对应的词，一个是 @synthesize，一个是 @dynamic。如果 @synthesize和 @dynamic都没写，那么默认的就是
`@syntheszie var = _var`;   

2、@synthesize 的语义是如果你没有手动实现 setter 方法和 getter 方法，那么编译器会自动为你加上这两个方法。  

3、①.当你在子类中重载了父类中的属性，你必须 使用 @synthesize 来手动合成ivar。   
②.当你同时重写了 setter 和 getter 时，系统就不会生成 ivar（实例变量/成员变量）。这时候有两种选择： 
`@interface Person : NSObject`   
`@property (nonatomic, copy) NSString *name;`   
`@property (nonatomic, assign) int age;`   
`@property (nonatomic, assign) int height;`   
`@end`  

`@implementation Student{
    int  _age;
}`  
`//@synthesize age = _age;`  
`- (int)age{`  
    `return _age;`  
`}`  
`- (void)setAge:(int)age{`  
    `_age = age;`  
`}`  
`@end`  

4、@dynamic 告诉编译器：属性的 setter 与 getter 方法由用户自己实现，不自动生成。（当然对于 readonly 的属性只需提供 getter 即可）。假如一个属性被声明为 @dynamic var，然后你没有提供 @setter方法和 @getter 方法，编译的时候没问题，但是当程序运行到 `instance.var = someVar`，由于缺 setter 方法会导致程序崩溃；或者当运行到 `someVar = var` 时，由于缺 getter 方法同样会导致崩溃。编译时没问题，运行时才执行相应的方法，这就是所谓的动态绑定。  

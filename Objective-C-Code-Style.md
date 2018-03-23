该代码规范基于 Github 的 [Github Objective-C Code Style](https://github.com/github/objective-c-style-guide) , 参考了[NYTimes Objective-C Code Style](https://github.com/NYTimes/objective-c-style-guide). 除了常见的空格, 换行的规范外, 还有一些常见的最佳实践.

对于大多数较为一致的东西并没有列出, 如果遇到根据规范不能确定的地方, 可以参考苹果官方的 [Coding Guidelines for Cocoa](https://developer.apple.com/library/mac/#documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html) 及官方的示例代码.

## 空格, 空行, 大括号

 * 使用空格而不是Tab进行缩进.  
 * 多用空白行来将代码分隔成一个个逻辑上相关的块.
 * 行尾不要留空格, 空白行前面不要留空格.
 * 关键字之后, 开括号前, 闭括号之后, 需要加空格; 开括号之后,闭括号之前, 不用加空格.
 * 二元操作符前后要各加一个空格, 一元操作符前面不有加空格.
 *  // /* 后面要留一个空格.
 * `if`, `else`, `else if`, `for`, `while`, `do` 等语句, 不管语句有几行都需要加上大括号.
 * 前大括号应该和相关联的语句在同一行, 后大括号需要另起一行.
 * 方法(method)的大括号需要另起一行.
 * 定义指针类型的变量, *号应该放在变量名前.
 * 方法声明中 `-`/`+` 后面加一个空格.

```c
void *ptr = &value + 10 * 3;
NewType a = (NewType)b;

for (int i = 0; i < 10; i++) {
    doCoolThings();
}

if (something == nil) {
	// do stuff
} else {
	// do other stuff
}

- (void)foo:(NSString *)parameter1 bar:(NSString *)parameter2
{
	NSLog(@"%@, %@", parameter1, parameter2);
}
```

## 文档及代码组织

 * 用 `#pragma mark` 将方法按功能和 protocol/delegate 分组.如下:
 
```objc
#pragma mark Properties

@dynamic someProperty;

- (void)setCustomProperty:(id)value {}

#pragma mark Lifecycle

+ (instancetype)objectWithThing:(id)thing {}
- (instancetype)init {}

#pragma mark Drawing

- (void)drawRect:(CGRect) {}

#pragma mark Another functional grouping

#pragma mark GHSuperclass

- (void)someOverriddenMethod {}

#pragma mark NSCopying

- (id)copyWithZone:(NSZone *)zone {}

#pragma mark NSObject

- (NSString *)description {}
```

## 声明  

 * 尽量使用 property 而非 ivar, 不想暴露给外部的 ivar 可以考虑用 private property 替代.
 * property 的声明里内存管理的 attribute 不能忽略不写, 即使是 `readonly` 的 property.
 * 如果 property 只在 `-init` 方法里面被修改, 应该将其声明为 `readonly`.
 * 除非编译器报错少了 `@synthesize`, 其他情况均不需要写 `@synthesize`, 如果写的话, 每个 @synthesize 需要单独写一行.
 * property 如果是不可变类型(immutable) 则应该使用 `copy`. (不可变类型指 `NSArray`, `NSString` 等, 可变类型指 `NSMutableArray`, `NSMutableString` 等),  `retain`/`strong` 只应该用在可变类型和没有实现 `<NSCopying>` 的对象上.
 * 声明 ivar 时变量名前面需要加上一个`_`.(和隐式 `@synthesize` 生成的保持一致)
 * 对象的类型和其所实现的 protocol 之间不要加空格.

  ```objc
@property (nonatomic, strong) NSObject<Protocol> *object;
  ```
  
 * 方法的声明里不要使用换行.
 * 类构造方法及 init 方法尽量返回 [instancetype](http://clang.llvm.org/docs/LanguageExtensions.html#related-result-types), 而不是 `id` 类型.
 
 ```objc
@interface Airplane
+ (instancetype)airplaneWithType:(CBAirplaneType)type;
- (instancetype)initWithString:(NSString *)name;
@end
```

## 表达式

 * 除了 `-init`, `dealloc` 及 accessor 方法外, 不要直接访问 ivar, 使用 `self.` 的方式进行访问.
 * 优先使用数组/字典字面量, 包表达式(如 `@(5)` ), 数组/字典下标方式, 而不是以前的类/对象里面的方法.
 * 除了 `BOOL` 类型外的比较, 应该显示写出相比较的对象.
 * 不要直接和 `YES` 进行比较, 因为 `YES` 实际上是1, BOOL 类型的值有 8 bit, 除 0 外的BOOL类型都可以为真,但不一定和 `YES` 相等.
 * 浮点变量不可以直接用 `==` 和 `!=` 进行比较.

## 控制结构

 * 尽早 return 或者 break, 一个方法中可以有多个 return.
 * for 循环不可以在循环结构体中循环变量, 防止 for 循环失去控制.
 * 在 switch 语句中, 每一个 case 分支和 default 要用 { } 括起来, { } 中的内容需要缩进.
 * switch 中 每个 case 都使用 break 结尾, 对于多个分支使用进行相同的情况,可以共用一个 break, 但要添加注释进行说明.


## 命名
 * 变量命名需表述出其用途, 尽量避免缩写, 如使用 `settingsButton`, `titleLabel`, `queryPasswordTimer` 而不是 `settingsBtn`, `titleLab`, `timer` 等.
 * Property, 局部变量, 方法名使用驼峰式命名法命名, 首字母小写; ivar 也以驼峰式命名法命名, 首字母小写, 但前面要加 `_`; class name, protocol name, category name 以驼峰式命名法命名, 首字母大写.
 * 其他可以参见官方的[命名规范](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html).
 
## Block

 * Blocks 的返回类型和其名称之间留一个格.
 * Block 的定义必要时应当省略其返回类型.
 * 如果 block 的参数是 `void`, 则在其定义里应该将参数省略.
 * block 声明里面的参数需要有名字, 除非这个block马上进行定义.

```objc
void (^blockName1)(void) = ^{
    // do some things
};

id (^blockName2)(id) = ^ id (id args) {
    // do some things
};
```
* 方法如果有 block 参数的话, 以以下方式进对齐

  ```objc
[UIView animateWithDuration:1.0 animations:^{
    // something
} completion:^(BOOL finished) {
    // something
}];
  ```
不要使用以下方式进行对齐

   ```objc
[UIView animateWithDuration:1.0
                 animations:^{
                     // something
                 }
                 completion:^(BOOL finished) {
                     // something
                 }];
   ```

## 字面量

 * 数组字面量和字典字面量前后需要加一个空格.
 * 字典字面量的键和冒号间没有空格, 值和冒号间留一个空格.

``` objc
NSArray *theStuff = @[ @1, @2, @3 ];

NSDictionary *keyedStuff = @{ GHDidCreateStyleGuide: @YES };
```

 * 比较长或者复杂的字面量应该分多行写, 每行结尾加一个逗号.

``` objc
NSArray *theStuff = @[
    @"Got some long string objects in here.",
    [AndSomeModelObjects too],
    @"Moar strings."
];

NSDictionary *keyedStuff = @{
    @"this.key": @"corresponds to this value",
    @"otherKey": @"remoteData.payload",
    @"some": @"more",
    @"JSON": @"keys",
    @"and": @"stuff",
};
```

## 单例

应当使用线程安全的方式来初始化单例对象, 如下.

```objc
+ (instancetype)sharedInstance {
  static id sharedInstance = nil;

  static dispatch_once_t onceToken;
  dispatch_once(&onceToken, ^{
    sharedInstance = [[self alloc] init];
  });

  return sharedInstance;
}
```
这样可以避免[某些奇怪的闪退](http://cocoasamurai.blogspot.com/2011/04/singletons-your-doing-them-wrong.html).

## 枚举类型

声明枚举类型时, 推荐使用 `NS_ENUM` 及 `NS_OPTIONS`, 因为编译器可以做更强的类型检查和代码补全.

**例如:**

```objc
typedef NS_ENUM(NSInteger, CBLeftMenuTopItemType) {
  CBLeftMenuTopItemMain = 1,
  CBLeftMenuTopItemShows = 2,
  CBLeftMenuTopItemSchedule = 3,
};
```


## 其他
  * 注释尽量说明代码**为什么**要这样做, 而不是做了什么.
  * 全局变量要有详细的注释, 对其功能, 取值范围, 访问信息及访问时注意事项进行说明.
  * .h 文件是类提供给外部的接口, 因此一些和内部实现相关的 ivar, property, method 尽量不要放在 .h 文件中, 因此也要提供尽量详细的注释.
  * 在.h文件中尽量少包含其他头文件.
  * 在给一些系统或者第三方的 Class 添加 category 时, 里面的方法要注意加上前缀.
  * 声明常量时尽量使用 staic 的 const 常量, 而不是宏定义.
  
  ```objc
static CGFloat const CBImageThumbnailHeight = 50.0;
   ```
   
  * `dealloc` 方法放到.m文件开头, @synthesize 和 @dynamic 之后.
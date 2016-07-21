
1.关键字
//null_unspecified
/**
 不确定是否为空
 __null_unspecified
 _Null_unspecified
 @property(nonatomic, strong) NSString *_Null_unspecified temp1;
*/
@property(nonatomic, strong) NSString *_Null_unspecified specified;


//null_resettable
/**
  get:不能返回为空，set可以返回空
  注意:如果使用 null_resettable,必须 重写get方法或者set方法，处理传递的值为空的情况
  书写方式 @property(nonatomic, strong,null_resettable) NSString *temp;
 
 */

/*
 NS_ASSUME_NONNULL_BEGIN 之间NS_ASSUME_NONNULL_END 宏之间的都是nonnull的
 
 NS_ASSUME_NONNULL_BEGIN
 
 @property(nonatomic, strong) NSString *temp;
 NS_ASSUME_NONNULL_END

 */


//__nullable
/**
 可以为null
 *  nullable 三种方法
 @property(nonatomic, strong,nullable) NSString *temp;
 
 @property(nonatomic, strong) NSString * _Nullable temp2;
 
 @property(nonatomic, strong) NSString * __nullable temp3;
 
 */

//nonnull
/**
*  非null
 @property(nonatomic, strong,nonnull) NSString *temp;
 
 @property(nonatomic, strong) NSString * _Nonnull temp2;
 
 @property(nonatomic, strong) NSString * __nonnull temp3;
*/



###########################泛型

@property(nonatomic, strong) NSMutableArray<NewsInfo *> *mutableArray;

@end

@implementation ViewController

/**
 *  泛型：限制类型
    使用场景
     1.在集合（数组，字典，NSSet)中使用泛型比较常见
     2.当声明一个类，类里面的某些书写的类型不确定，这时候我们才使用泛型。
    书写规范
    在类型后面定义泛型，NSMutableArray<UIImage *> *mutableArray
    修饰：
     只能修饰方法的调用
    好处：
     1.提高规范，减少交流
     2.通过集合取出来对象，直接当做泛型对象使用，可以直接使用点语法
        self.mutableArray[0].temp;
 
 */

/**
*  Person 开发语音Language ,iOS,Java

*/


/**
*  __covariant(协变）:用于数据强转类型，可以向上强转，子类，可以转成 父类，Person<__covariant ObjectType>

*
   __contravariant（逆变）：用于泛型数据强转类型，可以向下强转，父类可以转成子类Person<__contravariant ObjectType>

*/

-(void)touchesBegan:(NSSet<UITouch *> *)touches withEvent:(UIEvent *)event{
    
}
- (void)viewDidLoad {
    [super viewDidLoad];

    Person <Language *> *p = [[Person alloc]init];
    
    //self.mutableArray[0].temp;
    Person <IOS*> *iosP= [[Person alloc]init];
    
    //如果子类想给父类赋值，协变(__covariant)
    //Person<__covariant ObjectType>
    p = iosP;
    //父类强转成子类 逆变(__contravariant）
    //Person<__contravariant ObjectType>
    // iosP = p;
    //
    iosP.language =[IOS alloc];

__kindof关键字
/**
 *  __kindof ：表示当前类或者子类
    __kindof 书写格式：
    放在类型前面,表示修饰这个类型
    __kindof :在调用的时候，很清楚的知道返回类型
 */


 //id 1.不能在编译的时候检查真实类型，
 //   2.返回值，没有提示
具体来看：
NullReferenceException: Object reference not set to an instance of an object  
Shop.ShopItemUI..ctor () (at Assets/Shop/ShopItemUI.cs:19)
表示 Shop.ShopItemUI..ctor()，即 ShopItemUI 的构造出错。常见原因是在定义某字段时不是直接进行初始化，而且使用的是复杂的引用进行的初始化。
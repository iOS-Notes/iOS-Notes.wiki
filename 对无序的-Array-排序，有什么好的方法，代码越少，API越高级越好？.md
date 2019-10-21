苹果为我们提供了很多 Array 的排序方法，但原理上可以看到就是 Comparator (比较器) 和 Descriptor (描述器) 两种，像是 Selector 和 Function ，最终也是使用 Comparator 在做排序，只是响应方法不同。

先说说 Comparator ，如果数组中元素是 String 或 Number，首选 Comparator，可以将 compare: 方法的返回值直接作为 NSComparisonResult 返回值。实际的排序代码三行就可以搞定。当然用 Selector 和 Function，也是一样的效果，但需要写更多的代码。

例子一：

```
NSArray *sortedArray = [array sortedArrayUsingComparator:^NSComparisonResult(NSString *obj1, NSString *obj2) {
                if ([obj1 compare:obj2] == NSOrderedAscending) {
                    return NSOrderedAscending;
                } else if ([obj1 compare:obj2] == NSOrderedDescending){
                    return NSOrderedDescending;
                }else {
                    return NSOrderedSame;
                }
            }];
```


例子二：


```
- (void)arraySortUsingCompare {
    // 比较器 排序
    
    NSMutableArray *arr = [NSMutableArray array];
    for (int i = 0; i < 10; i ++) {
        int n = arc4random() % (10 - 0) + 1;
        [arr addObject:@(n)];
    }
    NSLog(@"排序前 ===== %@", arr);
    
    [arr sortUsingComparator:^NSComparisonResult(NSNumber *num1, NSNumber *num2) {
        //        return [num1 compare:num2];  // 正序
        return [num2 compare:num1]; // 倒序
        
    }];
    
    NSLog(@"排序后 %@", arr);
    
    arr = [NSMutableArray array];
    [arr addObject:@"Kobe Bryant"];
    [arr addObject:@"LeBorn James"];
    [arr addObject:@"Steve Nash"];
    [arr addObject:@"Stephen Curry"];
    [arr addObject:@"Monkey D Luffy"];
    [arr addObject:@"Roronoa Zoro"];
    
    NSLog(@"排序前 ==== %@", arr);
    
    [arr sortUsingComparator:^NSComparisonResult(NSString *str1, NSString *str2) {
        //        return [str1 compare:str2];  // 正序
        return [str2 compare:str1]; // 倒序
    }];
    
    NSLog(@"排序后 %@", arr);
}
```

但是如果需要针对一个对象的几个属性作为不同的维度去做排序，那选择 Descriptor，因为不需要根据利用属性对排序优先级写一大堆的逻辑判断。主要将所有参与比较的属性都放入描述器中即可，如果想对球员的年龄和号码（优先级分先后）进行排序，只需要依次加入描述器组，三行代码就可以完成。

```
- (void)arraySortUsingDescriptor {
    NSMutableArray *arr = [NSMutableArray array];
    
    Person *person = [[Person alloc] init];
    person.name = @"Ingram";
    person.age = 21;
    person.number = 14;
    
    [arr addObject:person];
    
    person = [[Person alloc] init];
    person.name = @"Ball";
    person.age = 21;
    person.number = 2;
    
    [arr addObject:person];
    
    person = [[Person alloc] init];
    person.name = @"Zubac";
    person.age = 21;
    person.number = 15;
    
    [arr addObject:person];
    
    NSSortDescriptor *ageDescriptor = [NSSortDescriptor sortDescriptorWithKey:@"age" ascending:YES];
    NSSortDescriptor *numberDescriptor = [NSSortDescriptor sortDescriptorWithKey:@"number" ascending:YES];
    [arr sortUsingDescriptors:@[numberDescriptor, ageDescriptor]];
    
    for (Person *person in arr) {
        NSLog(@"\n 球员姓名: %@ \n 球员号码: %d \n 球员年龄: %d \n -------- \n", person.name, person.number, person.age);
        
    }
}
```

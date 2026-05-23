# 二.*Pandas库*
## **1.简介**
$pandas库可以使用的数据结构有$
 $Series 一维$
$TimeSeries 时间索引$
$DataFrame 二维 是Series的容器$
$Panel三维（考试考，但已被弃用；现改为MultiIndex）$ 
## **2.Series一维数组**
```
import pandas as pd
d = pd.Series(range(5))
print(d)
```
Output:
```
0    0
1    1
2    2
3    3
4    4
dtype: int64
```
### 左侧列为索引（自动数值型）
```
Index_0 -> data_0
Index_1 -> data_1
Index_2 -> data_2
Index_3 -> data_3
```

--------------------------------------------------------------------------
### 常常与Numpy库搭配使用
```
import pandas as pd
import numpy as np
n = pd.Series(np.arange(1,5))
print(n)
```
Output:
```
0    1
1    2
2    3
3    4
dtype: int64
```
### Series 拥有 ndarray所有属性
```
import pandas as pd
b = pd.Series([9,8,7,6],  index = ['a', 'b', 'c', 'd'])
b.name = 'Series对象'
b.index.name = '索引列'
print(b)
print(b.index)
print(b.values)
```
Output:
```
索引列
a    9
b    8
c    7
d    6
Name: Series对象, dtype: int64
Index(['a', 'b', 'c', 'd'], dtype='object', name='索引列')
[9 8 7 6]
```

### 索引
Series可由Python列表创建；自定义索引后自动索引仍然存在
```
import pandas as pd
b = pd.Series([9, 8, 7, 6], index = ['a', 'b', 'c', 'd'])
print(b[3])
print(b['d'])
print(b[: 3])
print(b[['a', 'b', 'c']])
```
 
Output:
```
6
6
a    9
b    8
c    7
dtype: int64
a    9
b    8
c    7
dtype: int64
```

Series由标量值创建不能省略Index
```
import pandas as pd 
s = pd.Series(25, index = ['a', 'b', 'c', 'd'])
print(s)
```
Output:
```
a    25
b    25
c    25
d    25
dtype: int64
```
Series 也可以由字典类型创建
```
import pandas as pd
a = pd.Series({'a' : 9, 'b' : 8, 'c' : 7}, index = ['c', 'a', 'b', 'd'])
print(a)

```
 
 Output:
```
 c    7.0
a    9.0
b    8.0
d    NaN
dtype: float64
  
```
  ==注意：自定义索引不是左闭右开，自动索引才是。==
### Series的对齐操作
```
import pandas as pd  
import numpy as np  
a = pd.Series([1, 2, 3], index=['a', 'b', 'c'])  
b = pd.Series([1, 2, 3, 4], index=['a', 'b', 'c', 'd'])  
a + b
```
Output：
```
a,2.0
b,4.0
c,6.0
d,NaN
```


## **3.DataFrame数组**


|                     | column(axis = 1) |     |     |
| ------------------- | ---------------- | --- | --- |
| **index(axis = 0)** |                  |     |     |
|                     |                  |     |     |
|                     |                  |     |     |
|                     |                  |     |     |
### DataFrame类型创建
#### 方法一：DataFrame可以从二维ndarray对象创建
```
import pandas as pd
import numpy as np
a = pd.DataFrame(np.arange(10).reshape((2,5)))
print(a)
```

Output:
![[Pasted image 20260402204643.png]]

#### 方法二：DataFrame可以从一维ndarray、列表、字典、元组或Series构成的字典创建

```
import pandas as pd
dt = {'one': pd.Series([1, 2, 3], index = ['a', 'b', 'c']),
      'two': pd.Series([9, 8, 7, 6], index = ['a', 'b', 'c', 'd'])}
d = pd.DataFrame(dt)
print(d)
```


Output：
```
   one  two
a  1.0    9
b  2.0    8
c  3.0    7
d  NaN    6
```

```
import pandas as pd  
dt = {'省市': ['陕西','北京', '福建', '江苏', '辽宁'], '等级': ['A+','A+','A+','A+','A+'],  
      '总分': [58.4,57.4,56.0, 55.7, 53.9], '排名': [1,2,3,4,9]}  
d = pd.DataFrame(dt, index = ['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学'])  
print(d)
```

Output:
        省市  等级    总分  排名
西安交通大学  陕西  A+  58.4   1
对外经贸大学  北京  A+  57.4   2
厦门大学         福建  A+  56.0   3
南京大学         江苏  A+  55.7   4
大连理工大学   辽宁  A+  53.9   9

DataFrame类型属性
与Series类似，Dataframe对象也有index, values属性，同时还有column属性
import pandas as pd  
```
dt = {'省市': ['陕西','北京', '福建', '江苏', '辽宁'], '等级': ['A+','A+','A+','A+','A+'],  
      '总分': [58.4,57.4,56.0, 55.7, 53.9], '排名': [1,2,3,4,9]}  
d = pd.DataFrame(dt, index = ['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学'])  
print(d.index)
print(d.columns)
print(d.values)
```

output:
```
Index(['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学'], dtype='object')
Index(['省市', '等级', '总分', '排名'], dtype='object')
[['陕西' 'A+' 58.4 1]
 ['北京' 'A+' 57.4 2]
 ['福建' 'A+' 56.0 3]
 ['江苏' 'A+' 55.7 4]
 ['辽宁' 'A+' 53.9 9]]
```

### DataFrame数据提取
obj.iloc[val]         选取单个行
obj.iloc[:, val]       选取单个列或一组列
obj.iloc[val1, val2]同时选取行和列
obj.iat[val1, val2]  获得指定值  #iat局限性比较大

```
dt = {'省市': ['陕西','北京', '福建', '江苏', '辽宁'], '等级': ['A+','A+','A+','A+','A+'],  
      '总分': [58.4,57.4,56.0, 55.7, 53.9], '排名': [1,2,3,4,9]}  
d = pd.DataFrame(dt, index = ['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学'])  
print(d.iloc[4])
print(d.iat(4, 0))

```

output:
```
省市      辽宁
等级      A+
总分    53.9
排名       9
Name: 大连理工大学, dtype: object
辽宁
```
*但是loc属性就是用标签本身取值*
*而iloc就是按照纯粹的0，1，。。。取值*


此外还有d['总分']
d[2 : 4] (提取数据行)
d[d['省市'].isin(['辽宁'])]#选择省市是辽宁的数据行


### 条件过滤
```
import pandas as pd
dt = {'省市': ['陕西','北京', '福建', '江苏', '辽宁'], '等级': ['A+','A+','A+','A+','A+'],  
      '总分': [58.4,57.4,56.0, 55.7, 53.9], '排名': [1,2,3,4,9]}  
d = pd.DataFrame(dt, index = ['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学'])  
#print(d.loc(["大连理工大学", "南京大学"])) ?
print(d[d.总分 >= 56]) #布尔值判断
```

output：
```
        省市  等级    总分  排名
西安交通大学  陕西  A+  58.4   1
对外经贸大学  北京  A+  57.4   2
厦门大学    福建  A+  56.0   3
```


```
import pandas as pd
dt = {'省市': ['陕西','北京', '福建', '江苏', '辽宁'], '等级': ['A+','A+','A+','A+','A+'],  
      '总分': [58.4,57.4,56.0, 55.7, 53.9], '排名': [1,2,3,4,9]}  
d = pd.DataFrame(dt, index = ['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学'])  
#print(d.loc(["大连理工大学", "南京大学"])) ?
#print(d[d.总分 >= 56]) #布尔值判断
print(d[(d.总分 >=55) & (d["省市"].isin(["江苏", "辽宁"]))])
```

output：
```
      省市  等级    总分  排名
南京大学  江苏  A+  55.7   4
```

### 重排或改变索引 -- reindex()
参数
index
columns
fill_value


#### 重排
```
import pandas as pd
dt = {'省市': ['陕西','北京', '福建', '江苏', '辽宁'], '等级': ['A+','A+','A+','A+','A+'],  
      '总分': [58.4,57.4,56.0, 55.7, 53.9], '排名': [1,2,3,4,9]}  
d = pd.DataFrame(dt, index = ['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学'])  
d = d.reindex(index = ['大连理工大学', '对外经贸大学', '西安交通大学', '厦门大学', '南京大学'])
print(d)


```
output:
```
        省市  等级    总分  排名
大连理工大学  辽宁  A+  53.9   9
对外经贸大学  北京  A+  57.4   2
西安交通大学  陕西  A+  58.4   1
厦门大学    福建  A+  56.0   3
南京大学    江苏  A+  55.7   4
```
--------------------------------------------------------------------------
#### 新增（关键字：）
```
import pandas as pd
dt = {'省市': ['陕西','北京', '福建', '江苏', '辽宁'], '等级': ['A+','A+','A+','A+','A+'],  
      '总分': [58.4,57.4,56.0, 55.7, 53.9], '排名': [1,2,3,4,9]}  
d = pd.DataFrame(dt, index = ['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学'])  
newc = d.columns.insert(4, '新增')
d = d.reindex(columns = newc, fill_value = '牛逼')
print(d)

```
output:
```

        省市  等级    总分  排名  新增
西安交通大学  陕西  A+  58.4   1  牛逼
对外经贸大学  北京  A+  57.4   2  牛逼
厦门大学    福建  A+  56.0   3  牛逼
南京大学    江苏  A+  55.7   4  牛逼
大连理工大学  辽宁  A+  53.9   9  牛逼
```

### 设置索引 -- set_index()    #狭义的index
keys
drop:是否将索引列从列标签中删除（默认为True即删除）
append：是否替换现有索引还是新加索引（默认为False即替换）
inplace:  是否更改现有数据集（类似前面copy）
verify_integrity:检查是否索引有重复值（默认False即不检查）

#### 默认状态下是不保留被设置成index的column
```
import pandas as pd
data = {'Name':['Alice','Bob','Charlie'],
        'Age':[20, 18, 12],
        'City':['LA','HK','NY']}
df = pd.DataFrame(data)
df_indexed = df.set_index('Name')
print(df_indexed)
```
output:
```
         Age City
Name             
Alice     20   LA
Bob       18   HK
Charlie   12   NY
```
#### 关键字drop用于设置是否保留
```
import pandas as pd
data = {'Name':['Alice','Bob','Charlie'],
        'Age':[20, 18, 12],
        'City':['LA','HK','NY']}
df = pd.DataFrame(data)
df_indexed = df.set_index('Name', drop = False)#注意这的False不是字符串（字符串为真值）
print(df_indexed)
```
 output
```
             Name  Age City
Name                      
Alice      Alice   20   LA
Bob          Bob   18   HK
Charlie  Charlie   12   NY

```






### DataFrame数据类型的算术运算

#### drop()
用于删除Series和DataFrame指定行或列索引。
删除列标签必须指定axis = 1；行标签无所谓
```
import pandas as pd
dt = {'省市': ['陕西','北京', '福建', '江苏', '辽宁'], '等级': ['A+','A+','A+','A+','A+'],  
      '总分': [58.4,57.4,56.0, 55.7, 53.9], '排名': [1,2,3,4,9]}  
d = pd.DataFrame(dt, index = ['西安交通大学', '对外经贸大学', '厦门大学', '南京大学', '大连理工大学']) 
d = d.drop('大连理工大学')
e = d.drop('总分', axis = 1)
print(d)
print(e)
```
output：
```
        省市  等级    总分  排名
西安交通大学  陕西  A+  58.4   1
对外经贸大学  北京  A+  57.4   2
厦门大学    福建  A+  56.0   3
南京大学    江苏  A+  55.7   4
        省市  等级  排名
西安交通大学  陕西  A+   1
对外经贸大学  北京  A+   2
厦门大学    福建  A+   3
南京大学    江苏  A+   4
```

#### pandas整体的广播运算（缺项部分是NaN，运算默认浮点）
```
import pandas as pd
import numpy as np

a = pd.DataFrame(np.arange(12).reshape(3,4))
b = pd.DataFrame(np.arange(20).reshape(4,5))
print(a)
print(b)
print(a + b)
print(a*b)

```
output：
```
  0  1   2   3
0  0  1   2   3
1  4  5   6   7
2  8  9  10  11
    0   1   2   3   4
0   0   1   2   3   4
1   5   6   7   8   9
2  10  11  12  13  14
3  15  16  17  18  19
      0     1     2     3   4
0   0.0   2.0   4.0   6.0 NaN
1   9.0  11.0  13.0  15.0 NaN
2  18.0  20.0  22.0  24.0 NaN
3   NaN   NaN   NaN   NaN NaN
      0     1      2      3   4
0   0.0   1.0    4.0    9.0 NaN
1  20.0  30.0   42.0   56.0 NaN
2  80.0  99.0  120.0  143.0 NaN
3   NaN   NaN    NaN    NaN NaN
```
为了避免NaN我们可以用.add(syntax,  fill_value = val)或.mul(syntax,  fill_value = val)
#### 低维度的运算会作用到高维度的全体
对于series和DataFrame的运算，一般低维的series的index会被当作列标签进行匹配（这有点反直觉，尤其我们之前使用了series去创建dataframe；但其实仔细想这其实更符合广播运算的自范性）
```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(20).reshape(4,5))
a = pd.Series(np.arange(4))
print(b-a)
```
output：
```
      0     1     2     3   4
0   0.0   0.0   0.0   0.0 NaN
1   5.0   5.0   5.0   5.0 NaN
2  10.0  10.0  10.0  10.0 NaN
3  15.0  15.0  15.0  15.0 NaN
```
当然，必然会存在于此相反的方向的运算，但我们就需要指定(axis = 0)注意，这里教科书可能会写指定在0轴上进行运算；这句话其实一点也不接地气；事实上他想说的是作为行标签进行运算😊(所以上面那个运算等价于axis = 1（默认))
```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(20).reshape(4,5))
a = pd.Series(np.arange(4))
print(b.sub(a, axis = 0))
```
output:
```
    0   1   2   3   4
0   0   1   2   3   4
1   4   5   6   7   8
2   8   9  10  11  12
3  12  13  14  15  16
```

#### 比较运算
是一种返回bool值的运算，对于高维-低维之间的运算同上面的一样，默认axis = 1（列标签）
```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(20).reshape(4,5))
a = pd.DataFrame(np.arange(19,-1,-1).reshape(4,5))
c = pd.Series(np.arange(5))
print(a>b)
print(b>c)
```

output：
```
       0      1      2      3      4
0   True   True   True   True   True
1   True   True   True   True   True
2  False  False  False  False  False
3  False  False  False  False  False
       0      1      2      3      4
0  False  False  False  False  False
1   True   True   True   True   True
2   True   True   True   True   True
3   True   True   True   True   True
```

#### 数据排序

.sort_index(axis = 0 , ascending = True)：按照索引对表格进行排序
.sort_values()：按照数值对表格进行排序

##### .sort_index()
```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(12).reshape(4,3),
    columns = ['math','Chinese','English'], index=['104','101','103','102'])
print(b)
print(b.sort_index())#默认axis = 0（按照行标签进行排序）
print(b.sort_index(ascending = False))#对上述进行降序
print(b.sort_index(axis = 1,ascending = False))#在本题就是按照从大到小的字母顺序
```

output：
```
     math  Chinese  English
104     0        1        2
101     3        4        5
103     6        7        8
102     9       10       11
     math  Chinese  English
101     3        4        5
102     9       10       11
103     6        7        8
104     0        1        2
     math  Chinese  English
104     0        1        2
103     6        7        8
102     9       10       11
101     3        4        5
     math  English  Chinese
104     0        2        1
101     3        5        4
103     6        8        7
102     9       11       10
```

##### .sort_values()
针对“对行排序但是axis = 1‘我们可以把整个表格想象成一根根轴这样会好很多
```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(12).reshape(4,3),
    columns = ['math','Chinese','English'], index=['104','101','103','102'])
print(b)
print(b.sort_values('math',ascending = False))#按照math列进行排序
print(b.sort_values('101', axis = 1, ascending = False))
#按照101行进行排序但必须指明axis=1列标签
```
output：
```
     math  Chinese  English
104     0        1        2
101     3        4        5
103     6        7        8
102     9       10       11
     math  Chinese  English
102     9       10       11
103     6        7        8
101     3        4        5
104     0        1        2
     English  Chinese  math
104        2        1     0
101        5        4     3
103        8        7     6
102       11       10     9
```

sort_values()对NaN的不敏感性（排序时会把NaN放到最后）
```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(12).reshape(4,3),
    columns = ['math','Chinese','English'], index=['104','101','103','102'])
d = b.reindex(index = ['101','105','102'])
print(d)
print(d.sort_values('math'))
```

output
```
     math  Chinese  English
101   3.0      4.0      5.0
105   NaN      NaN      NaN
102   9.0     10.0     11.0
     math  Chinese  English
101   3.0      4.0      5.0
102   9.0     10.0     11.0
105   NaN      NaN      NaN
```


## pandas库统计分析函数
pandas 包括 sum，count， mean, median,var,std,min(他们默认都是在0轴axis = 0运算)注意上文我提出的一根根轴的思想

```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(12).reshape(4,3),
    columns = ['math','Chinese','English'], index=['104','101','103','102'])
print(b)
print(b.describe())
```

output:
```
     math  Chinese  English
104     0        1        2
101     3        4        5
103     6        7        8
102     9       10       11
           math    Chinese    English
count  4.000000   4.000000   4.000000
mean   4.500000   5.500000   6.500000
std    3.872983   3.872983   3.872983
min    0.000000   1.000000   2.000000
25%    2.250000   3.250000   4.250000
50%    4.500000   5.500000   6.500000
75%    6.750000   7.750000   8.750000
max    9.000000  10.000000  11.000000
```
当然还有累计统计分析函数cumsum, cumprod, cummax, cummin等
他们主要用于对序列中的前n个数进行累计统计运算，以减少for循环的使用，是的数据运算更加灵活


| 方法             | 说明                                 |
| -------------- | ---------------------------------- |
| .cumsum()      | 依次给出前1、2、3、..n个数的和                 |
| .cumprod()     | 依次给出前1、2、3、..n个数的积                 |
| .cummax()      | 依次给出前1、2、3、..n个数的最大值               |
| .cummin()      | 依次给出前1、2、3、..n个数的最小值               |
| .rolling(w).方法 | 滚动计算相邻w个数（应用方法：mean()/var()/sum()） |
```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(12).reshape(4,3),
    columns = ['math','Chinese','English'], index=['104','101','103','102'])
print(b)
print(b.cumsum())
```
output：
```
     math  Chinese  English
104     0        1        2
101     3        4        5
103     6        7        8
102     9       10       11
     math  Chinese  English
104     0        1        2
101     3        5        7
103     9       12       15
102    18       22       26
```

```
import pandas as pd
import numpy as np


b = pd.DataFrame(np.arange(12).reshape(4,3),
    columns = ['math','Chinese','English'], index=['104','101','103','102'])
print(b)
print(b.rolling(2).sum())
```
output:
```
     math  Chinese  English
104     0        1        2
101     3        4        5
103     6        7        8
102     9       10       11
     math  Chinese  English
104   NaN      NaN      NaN
101   3.0      5.0      7.0
103   9.0     11.0     13.0
102  15.0     17.0     19.0
```

#### 数据相关分析函数

协方差：用于测量两个变量的线性关系（正即正相关，负即负相关，0则无关；数值大小无意义）
相关系数：用于测量线性相关性（绝对值越接近一越相关）
```
import pandas as pd

gpa= pd.Series([4.2,4,4,3.9,3.85])
早八次数 = pd.Series([0,1,2,3,4,5])
print(gpa.cov(早八次数))
print(gpa.corr(早八次数))
```
output:

```
-0.20000000000000007
-0.9428090415820631
```


## 事务（Transaction）
>  Document下的扩展方法，可以用于快速的开启事务，而所执行的代码以委托的形式代入。
```C#
document.NewTransaction(()=>
{
    //todo
})
```

## 子事务（SubTransaction）

```C#
document.NewTransaction(()=>
{
    //todo
})
```

## 事务组（TransactionGroup）
>  Document下的扩展方法，可以用于将所有事务打包，这样做法的好处是在历史记录中仅保留一条记录。

> 即所有事务的操作打包为一个完成的事务组，当我们按Ctrl+Z回撤时仅需一次。

```C#
document.NewTransaction(()=>
{
    //todo
})
```
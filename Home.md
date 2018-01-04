# SurveyResource API

## 根据产品类型获取问卷，按最后更新时间倒序排列

> 接口地址：/api/v2/survey
>
> 请求方式： GET
>
> 授权校验：有
>
**请求参数**
> @param ownerId 
>
> @param realm
>
> 返回类型 : List<Survey> 

**返回格式：json**

##  获取用户问卷

> 接口地址：/api/v2/survey/getSurvey
>
> 请求方式： GET
>
> 授权校验：有
>
**请求参数**
> @param status
>
> 返回类型 : List<Survey> 

**返回格式：json**
>``

##  获取用户必要问卷

> 接口地址：/api/v2/survey/userMustSurvey
>
> 请求方式： GET
>
> 授权校验：有
>
**请求参数**
> @param ownerId 
>
> @param realm
>
> 返回类型 : List<Survey> 

**返回格式：json**
>``

##  根据类型获取用户问卷

> 接口地址：/api/v2/survey/userSurvey
>
> 请求方式： GET
>
> 授权校验：有
>
**请求参数**
> @param ownerId 
>
> @param realm
>
> @param type
>
> 返回类型 : List<Survey> 

**返回格式：json**

>``


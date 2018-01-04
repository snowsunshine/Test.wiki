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

##  根据状态获取用户问卷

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

##  获取问卷详细信息

> 接口地址：/api/v2/survey/{id}
>
> 请求方式： GET
>
> 授权校验：有
>
**请求参数**
> @param id 
>
> 返回类型 : Survey

**返回格式：json**

>``

## 填写调查问卷

> 接口地址：/api/v2/survey/user/{userId}/surveyFillingUpdate
>
> 请求方式： POST
>
> 授权校验：有
>
**请求参数**
> @param id
> 
> @param userId
> 
> @param surveyId
> 
> @param fillingStatus
> 
> @param score
> 
> @param rank
> 
> @param content
> 
> @param surveyFillingId
> 
> @param upType (true：新建，false：修改)
> 
> 返回类型 : Response

**返回格式：json**

>``

##  当前用户已完成问卷列表，根据最后更新时间倒序排列

> 接口地址：/api/v2/survey/user/{userId}/surveyFillingQuery
>
> 请求方式： GET
>
> 授权校验：有
>
**请求参数**
> @param userId
>
> @param surveyId
>
> @param isSingle
>
> 返回类型 : List<SurveyFilling>

**返回格式：json**

>``

##  根据交易所获取当前用户已完成问卷列表，根据最后更新时间倒序排列

> 接口地址：/api/v2/survey/user/{userId}/surveyFillings
>
> 请求方式： GET
>
> 授权校验：有
>
**请求参数**
> @param userId
>
> @param ownerId
>
> @param realm
>
> @param type
>
> @param isSingle
>
> 返回类型 : Response

**返回格式：json**

>``

##  获取问卷填写详细信息

> 接口地址：/api/v2/survey/filling/{id}
>
> 请求方式： GET
>
> 授权校验：有
>
**请求参数**
>  @param id
>
> 返回类型 : SurveyFilling

**返回格式：json**

>``
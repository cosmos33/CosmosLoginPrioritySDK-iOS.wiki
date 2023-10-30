0.1.4 体验版 引入mob一键登录


  sdk位置:

  pod 'CosmosLoginPrioritySDK', :git => 'git@github.com:cosmos33/CosmosLoginPrioritySDK-iOS.git', :branch => 'dev'
  

  初始化:

  操作和之前相同,需要增加配置一对新的appid:  
  CosmosOperatorLoginManager.registerAppId("", appKey: "", type: .mob, encrypType: nil)


  是否使用mob进行一键登录:
  CosmosOperatorLoginManager.setMobEnagle(true)


  验证:

  if let jsonDict = dict["sdkJson"] as? [String:Any] {
      dict["sdkJson"] = jsonDict.jsonString
  }

  把sdkJson下数据,以json形式透传给服务器即可

0.1.3 解决短时间内重新登录异常问题

0.1.1 版本更新了联通的sdk,因为是完全不同的sdk,所以需要申请联通新的sdk的新的appid和appkey,联通老版本的sdk支持到23.12.31.需要在此之前及时升级.
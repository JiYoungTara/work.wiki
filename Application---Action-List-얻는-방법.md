1.  설정 > 애플리케이션 화면에서 액션리스트를 불러올 만한 것을 찾았다. (개발자 도구 -> 네트워크 -> c.nfl 을 하나하나 보면서 찾았다) -> 
apc_action 을 통해서 애플리케이션에 관한 action list 와 action detail 값들을 가져올 수 있다. 


```
// Request
{"category":"admin","opcode":"apc_action","cmd":"get","data":{"aid":"app3"},"option" : "details":"aid,acid,name,apc_rule,color_base,enabled,description"}}

// Response
{status: "success", code: 200,…}
code: 200
data: {apc_action: [{aid: "app3", acid: "6", name: "6",…}, {aid: "app3", acid: "9", name: "9",…},…]}
apc_action: [{aid: "app3", acid: "6", name: "6",…}, {aid: "app3", acid: "9", name: "9",…},…]
0: {aid: "app3", acid: "6", name: "6",…}
acid: "6"
active: false
aid: "app3"
allowed: true
apc_rule: {control: "dynamic", access_mode: "normal", wtimeout: {min: 6, max: 20, tps: 5},…}
color_base: "#FDD62F"
description: ""
enabled: false
name: "6"
permission: "A"
```

2. apc_action은 setting/application에서 사용된다.(다른곳에서도 사용된다) 
```
$routeProvider.when('/setting/application',
      routeConfig.config('../partials/setting/applications.html', 'controllers/setting/applications',
	        { directives: ['directives/setting/application_app_infotable'],
	          services: ['services/setting/application/application', 'services/tabulator', 'services/setting/application/nf_access_control']  }));
// services/setting/application/application 서비스 -->  settingAppApplication 을 리턴한다.

```

3.  applications.html / applications.js
```
// applications.html
<div class="commonBody" style="min-height: 580px; user-select:text;" ng-include="contentsUrl"></div>

// applications.js
$scope.contentsUrl = 'partials/setting/applications/applications_app.html';
$scope.appsAppController = '/js/controllers/setting/applications/applications_app.js';
```

4. applications_app.html / applications_app.js 
``` 
// applications_app.html
<div class="appContent appTabSetting" ng-controller="appsAppController">  // 컨트롤러를 사용
	<div class="contentLeft commonLayout" ng-include="contentLeft"></div> 

// applications_app.js
function viewPage(pathLeft, pathMiddle, pathRight, path4th) {
   if (pathLeft) { $scope.contentLeft = pathLeft; } }

$scope.appListTable = {
       method: { clickRow: clickAppListItem.bind(settingAppApplication) }};

function clickAppListItem(item){
   this.getInfoData('application', function (data){
	$scope.appInfoTable.details.key_num = application.key_num;
	$scope.appInfoTable.details.color_base = application.color_base;
	$scope.appInfoTable.details.name = application.name;
	$scope.appInfoTable.details.id = application.aid;
	$scope.appInfoTable.details.regTime = nsDateFormat(application.reg_time * 1000, window.NSTimeFormat);
	$scope.appInfoTable.checkbox.checked = application.enabled;
	$scope.appInfoTable.details.description = application.description;

        _this.getListData('apc_action', function (actionData) {...}

 	viewPage('partials/setting/applications/app/application_info.html', PAGE_ACTION_SELECTED, PAGE_BLANK);
   }) }
```

5. this.getInfoData 에서의 this는 .bind 되었기 때문에 settingAppApplication을 의미한다. settingAppApplication 은 서비스의 application.js를 의미한다.

```
		getInfoData: function(type, callback) {
			if (!type) {
				return;
			}

			var providerData = getTargetObjForInfoData(this.target, type);
			var details = getDetailsForInfoData(type);
			this.provider.sendProtocol({
				category: 'admin',
				opcode: type,
				command: 'get',
				data: providerData,
				option: {
					details: details
				}
			}, {
				ret: {
					success: function(data) {
						if (callback && typeof callback === 'function') {
							callback(data);
						}
						data = null;
					},
					error: function(e) {
						console.log(e);
						e = null;
					}
				}
			}, 'POST');
		}
```





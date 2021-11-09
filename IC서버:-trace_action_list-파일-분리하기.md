RulesetFlowchartContents 안에
```
// property, traceflow를 보여주는 div
<div style="background-color: rgb(27, 28, 28); position: absolute; width: 345px; top: 0px; right: 0px; bottom: 0px; z-index: 5; opacity: 0.8;>

// 규칙세트를 보여주는 div
<div style="position:absolute; left:0px; width:220px; top: 0px; bottom:0px;" >

// 캔버스 부분 div
<div style="position: absolute; inset: 0px 0px 0px 220px; -webkit-tap-highlight-color: rgba(255, 255, 255, 0); cursor: auto; height: 574px;" >
```


  > 캔버스 부분에 action_btn 안의 title="Trace Flow Action List" 와 title ="Palette" 가 있음. Trace Flow Action List 버튼을 클릭하면>   historyActionListMakeDiv 으로 div를 생성함 
--> 현재 historyActionListMakeDiv 이 부분은 String 값으로 만들어져 있는 순수 자바스크립트이기 때문에 AngularJS 의 Directive 방식으로 변경해주어야 한다.
--> 문제는,, ㅋㅋ Direcetive를 어떻게 하는지 잠시 까먹었다는 ... 


> getActionList 에서 data를 가져온 뒤 historyActionListMakeDiv 를 만들어줌
> 현재 getActionList 는 this.getNFProvider().getHistoryActionInfo 을 가져오는 형식으로 nf2에서 서버와 통신하는 방식으로 되어있다.
--> 서버가 구현이 되지 않았기 때문에 일단 가짜 데이터를 넣고 테스트 해야할 것 같다.

# 피니엔진 매크로 래퍼런스

## 개요

이 페이지에서는 피니엔진에서 기본으로 제공하는 기능을 서술하고 있습니다.

매크로는 [LNX 스크립트](LNX_Script)를 사용하기 때문에 미리 문법을 숙지하고 읽으면 이해에 도움이 됩니다.

기존 매크로에서 벗어난 기능을 사용하고 싶다면 [Cocos2d-x](http://cocos2d-x.org/)와 [Lua](http://ko.wikipedia.org/wiki/%EB%A3%A8%EC%95%84_(%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D_%EC%96%B8%EC%96%B4))를 사용해 모듈을 개발할 수 있습니다. 모듈 개발에 관한 자세한 내용은 본 위키의 [부가기능 개발하기](PiniAPI) 문서를 참고하십시오.

## 매크로 목록

### 기본

#### 수학

 - [랜덤 매크로](Reference.Random)
 - [소수점버림 매크로](Reference.Floor)
 - [반올림 매크로](Reference.Round)
 - [수변환 매크로](Reference.To_Integer)
 - [시간정보 매크로](Reference.Date_Info)

#### 문자열

 - [문자열일부 매크로](Reference.Substring)

#### 데이터

 - [변수 매크로](Reference.Variable)
 - [제이슨파싱 매크로](Reference.JSON_Parse)
 - [엑셀 매크로](Reference.XLSX_Data)
 - [기본값 매크로](Reference.Set_Default_Parameter)
 - [기본값해제 매크로](Reference.Unset_Default_Parameter)

#### 흐름 제어

 - [북마크이동 매크로](Reference.Goto_Bookmark)
 - [스크립트 매크로](Reference.Script)
 - [멈춤 매크로](Reference.Stop)
 - [클릭대기 매크로](Reference.Wait_Click)
 - [대기 매크로](Reference.Wait)
 - [게임종료 매크로](Reference.Quit_Application)
 - [저장 매크로](Reference.Save)
 - [저장체크 매크로](Reference.Save_Check)
 - [저장삭제 매크로](Reference.Save_Delete)
 - [불러오기 매크로](Reference.Load)
 - [메모리최적화 매크로](Reference.Cleanup_Memory)
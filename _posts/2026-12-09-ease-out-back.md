---
layout: post
title: "유니티에서 EaseOutBack 구현하기"
description: "마우스로 UI객체 이동시키기와 EaseOutBack 효과"
category: BLOG
tags: [C#, UnityEngine]
cover: ""
---

## 사담

Velog는 삭제하고 GitHub Pages로 이사 왔다.

Velog에서는 누군가에게 보인다는 생각에 공부 노트를 정갈하게 작성하는 데 에너지와 집중력이 분산되었다.

때문에 좀 더 비공개적인 느낌이 나는 GitHub Pages로 이사오게 되었다. (public이긴 함)

여기서 편하게 오로지 내 머릿속에 기술들을 정리하고 집어넣는다는 데 집중하며 글을 작성해야지.

그리고 시간 나면 웹 게임도 올려 봐야겠음.

---


첫 번째 글로 유니티에서 UI객체 움직이기.

엔진에서 기본으로 제공하는 객체 이동 관련 API와 함께 EaseOutBack 공식까지 살펴볼 예정.


## 기본 세팅

```cs
using UnityEngine.EventSystems;

public interface IDraggable : IPointerDownHandler, IPointerUpHandler, IDragHandler
{

}
```
마우스 Down, Up, Drag 인터페이스를 묶은 `IDraggable` 인터페이스 먼저 만들어줌.
IBeginDragHandler, IEndDragHandler 인터페이스도 있지만 이번 공부에서는 IPointerDownHandler, IPointerUpHandler 사용.





```cs
using UnityEngine;
using UnityEngine.EventSystems;

public class DraggableButton : MonoBehaviour, IDraggable
{
    
    public void OnDrag(PointerEventData eventData)
    {
        Debug.Log("드래그중");
    }

    public void OnPointerDown(PointerEventData eventData)
    {
        Debug.Log("누름");
    }

    public void OnPointerUp(PointerEventData eventData)
    {
        Debug.Log("뗌");
    }
}
```
Button객체에 위 컴포넌트 붙이고 로그 확인.
UI 계층이 Canvas -> Button -> Text라고 했을 때 Text가 Raycast에 감지되면 EventSystem이 Text부터 계층 구조를 따라 올라가면서 이벤트를 처리할 수 있는 부모 객체를 찾음.
Text의 Raycast Target이 켜져있고 OnPointerDown이 Button 객체에만 있을 경우 Text를 클릭하면 계층 구조를 타고 올라가 Button 객체의 OnPointerDown이 호출됨.
드래그하여 객체를 이동시켜놓고 놓는 순간 제자리로 돌아가게 할 예정인데 돌아가는 동안 Button의 Image 컴포넌트에 있는 Raycast Target을 false하여 이동 중 선택되지 않도록 할 예정.
때문에 Text의 Raycast Target은 미리 꺼놓을 것.




```cs
using UnityEngine;
using UnityEngine.EventSystems;
using UnityEngine.UI;

public class DraggableButton : MonoBehaviour, IDraggable
{
    private RectTransform _rect;
    private Image _img;

    private Vector3 _initialPosition;

    private bool _isSelected = false;

    private void Awake()
    {
        _rect = GetComponent<RectTransform>();
        _img = GetComponent<Image>();
    }

    private void Start()
    {
        _initialPosition = _rect.position;
    }

    public void OnDrag(PointerEventData eventData)
    {
        if (!_isSelected)
            return;

        _rect.position += (Vector3)eventData.delta;
        Debug.Log("객체 움직이는 중");
    }

    public void OnPointerDown(PointerEventData eventData)
    {
        _isSelected = true;
        Debug.Log("객체 선택됨");
    }

    public void OnPointerUp(PointerEventData eventData)
    {
        _isSelected = false;
        _rect.position = _initialPosition;
        Debug.Log("뗌");
    }
}
```
클릭 후 드래그로 이동시키다가 떼면 처음 위치로 돌아가는 로직.
`eventData`가 많은 걸 가지고 있어 너무 편함.
`eventData.delta`는 이전 입력 갱신 대비 마우스 위치 변화량인데 객체를 클릭한 순간의 위치에서부터 따라 움직이게 됨.
`eventData.position`으로 구현하였을 경우에는 객체의 Pivot이 커서위치로 순간이동하기 때문에 부자연스러움.(여기서는 Button객체의 Pivot이 센터로 되어있음)



기본적인 구현은 완료되었지만 이게 목표가 아니다.
단순히 원래 위치로 조용히 돌아가 안착하는 움직임이 아닌 목표 위치를 살짝 넘었다가 돌아오는 효과(EaseOutBack)를 원한다.





## EaseOutBack


#### 시간 기반 보간
```cs
float duration = 0.4f;
float elapsed = 0f;

while (elapsed < duration)
{
    elapsed += Time.deltaTime;


    float t = Mathf.Clamp01(elapsed / duration);


    await Awaitable.NextFrameAsync();
}
```
움직임 공식에 들어가기 앞서 다양한 곳에서 유용하게 사용되는 패턴이 있는데 정해진 시간의 범위를 0 ~ 1 비율값을 얻는 것.
지나간 시간 / 전체 소요 시간으로 시간을 정규화.
`Mathf.Clamp01` 함수를 사용하여 0 ~ 1 범위 제한.
시간 기반 보간 매개변수로 자주 사용됨.


#### 시간 대비 이동률
위에서 구한 시간에 따라 일정하게 증가하는 t값을 가지고 시간에 따른 이동률을 구할 수 있음.

```cs
while (elapsed < duration)
{
    elapsed += Time.deltaTime;

    float t = Mathf.Clamp01(elapsed / duration);

    // _a, _b, _c는 같은 시간에 목표 지점에 도착함
    _a.position = aStart + Vector3.right * distance * t * t;
    _b.position = bStart + Vector3.right * distance * t;
    _c.position = cStart + Vector3.right * distance * t * t * t;

    await Awaitable.NextFrameAsync();
}
```
`t`: 변화없는 이동 속도로 `Linear` 효과
`t * t`: 일정한 가속으로 점점 빨라지는 `EaseInQuad` 효과
`t * t * t`: 처음에 가장 느리지만 가속도까지 점점 증가하는 `EaseInCubic` 효과

목표 지점에 도착하는 시간은 같지만 과정이 다름.



### EaseOutBack 공식

```cs
private float EaseOutBack(float t)
{
    float c = 1.70158f;

    t -= 1f;

    return 1f + ((c + 1f) * (t * t * t)) + (c * t * t);
}
```
목표 지점을 살짝 넘었다가 다시 돌아오는 Ease Out Back 공식
`t -= 1f`는 시간 진행률을 0 ~ 1에서 -1 ~ 0으로 변환하여 3차항과 2차항의 부호를 다르게 만들어 줌.
3차항(`(c + 1f) * t * t * t`)이 음수, 2차항(`c * t * t`)이 양수이고 `t`가 0에 가까워질수록 두 항의 절댓값이 작아짐.(0에 가까워짐)
`t`가 0에 가까워지는 과정에서 2차항의 절댓값이 3차항의 절댓값보다 커지는 구간이 생김.
그 구간이 1을 초과하는 구간으로 목표 지점을 넘는 순간임.
결국 두 항 모두 0이 되고 목표지점으로 돌아감.


`c`는 초과 이동량을 조절하는 상수인데 저 값은 초과 이동량(Overshoot) 10%를 뜻하고 Back Easing 공식에서의 기본값이라고 함.
Overshoot 10%는 전체 이동 거리의 최대 약 10%만큼 목표 지점을 초과한다는 뜻.
1f~ 1.70158f이 자연스러운 값.





### 최종 구현

```cs
public async void OnPointerUp(PointerEventData eventData)
{

    if (!_isSelected)
        return;

    _img.raycastTarget = false;
    _isSelected = false;
    Debug.Log("뗌");

    Vector3 start = _rect.position;
    float duration = 0.4f;
    float elapsed = 0f;

    while (elapsed < duration)
    {
        float t = Mathf.Clamp01(elapsed / duration);

        elapsed += Time.deltaTime;

        float ease = EaseOutBack(t);


        _rect.position = Vector3.LerpUnclamped(start, _initialPosition, ease);

        await Awaitable.NextFrameAsync();
    }

    _rect.position = _initialPosition;
    _img.raycastTarget = true;
}
```
`Lerp`는 보간 매개변수를 0 ~ 1 범위로 제한함.
`LerpUnclamped`는 보간 매개변수의 범위를 제한하지 않기 때문에 EaseOutBack에 사용됨.
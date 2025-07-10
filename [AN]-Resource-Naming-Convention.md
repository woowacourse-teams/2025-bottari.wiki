## 목차

- [Layout](#layout)
- [ID (View ID)](#id-view-id)
- [Drawable](#drawable)
  - [상태 Selector](#상태-selector)
  - [Background 스타일 예시](#background-스타일-예시)
- [Dimension](#dimension)
  - [Margin / Padding](#margin--padding)
  - [Height / Size](#height--size)
- [String](#string)
- [Theme / Style](#theme--style)
  - [기본 규칙](#기본-규칙)
  - [Base Style / Theme](#base-style--theme)

---

## Layout

**형식**: `<WHAT>_<WHERE>`

| Prefix       | 설명                                             |
|--------------|--------------------------------------------------|
| activity_    | Activity에서 사용되는 레이아웃                   |
| fragment_    | Fragment에서 사용되는 레이아웃                   |
| dialog_      | Dialog에 사용되는 레이아웃                       |
| view_        | CustomView에서 사용되는 레이아웃                 |
| item_        | RecyclerView, GridView 등 ViewHolder 레이아웃   |
| layout_      | `<include />`용 공통 레이아웃                    |

---

## ID (View ID)

**형식**: `<WHAT>_<DESCRIPTION>`

- WHAT은 View 이름을 축약한 prefix
- 버튼 기능은 `ImageView`, `TextView`만 사용 (Button, ImageButton 지양)
- 단순 visibility 용도일 경우 `view_xxx` 허용

| View Type           | Prefix        |
|---------------------|---------------|
| TextView            | tv_           |
| ImageView           | iv_           |
| CheckBox            | cb_           |
| RecyclerView        | rv_           |
| EditText            | et_           |
| ProgressBar         | pb_           |
| FrameLayout         | fl_           |
| NestedScrollView    | nsv_          |
| Space               | space_        |
| Switch              | switch        |
| AbcDeFgh (Camel)    | adf_          |
| Abcdef (Pascal)     | abcdef_       |
| MyCustomView        | my_custom_view |
| YourView            | your_view     |

---

## Drawable

**형식**: `<WHAT>(_<WHERE>)_<DESCRIPTION>(_<SIZE>)`

- WHERE: 위치 정보 (여러 곳에 쓰일 경우 생략 가능)
- SIZE: 크기 정보 (하나뿐이면 생략 가능)

| Prefix     | 설명                         |
|------------|------------------------------|
| btn_       | 버튼 용 이미지               |
| ic_        | 아이콘 (버튼이 아닌 이미지)  |
| bg_        | 배경 이미지                  |
| img_       | 사진 또는 일러스트 이미지    |
| div_       | 구분선 이미지                |

### 상태 Selector

| 상태     | Suffix      |
|----------|-------------|
| Normal   | _normal     |
| Pressed  | _pressed    |
| Focused  | _focused    |
| Disabled | _disabled   |
| Selected | _selected   |

### Background 스타일 예시

- `bg_white_to_sky_blue.xml`: 상태 변화 (white → sky_blue)
- `bg_white_radius_24dp.xml`: 흰 배경 + 24dp radius
- `bg_stroke_sky_blue_radius_8dp.xml`: 투명 배경 + sky_blue stroke + 8dp radius

---

## Dimension

**형식**: `<WHERE>_<DESCRIPTION>_<WHAT>`

- 재사용 가능 시 `@dimen/xxx`로 정의
- 일회성일 경우 `16dp` 등 직접 사용 가능

### Margin / Padding

공통 간격은 다음과 같이 정의합니다.

```xml
<dimen name="space_x_small">8dp</dimen>
<dimen name="space_small">12dp</dimen>
<dimen name="space_median">16dp</dimen>
<dimen name="space_s_large">18dp</dimen>
<dimen name="space_large">20dp</dimen>
<dimen name="space_x_large">24dp</dimen>
```

### Height / Size

- 세로 전용: `height`
- 1:1 비율: `size`

```xml
<dimen name="toolbar_height">56dp</dimen>
<dimen name="register_input_view_default_height">280dp</dimen>
<dimen name="register_input_view_collapse_height">200dp</dimen>
<dimen name="dealer_profile_image_size">48dp</dimen>
```

---

## String

**형식**: `<WHERE>_<DESCRIPTION>`

- 공통 텍스트: `all_` prefix 사용
- 문단형 텍스트는 개행 시 `\n`을 사용

```xml
<string name="sample">문단 첫번째줄
\n문단 두번째줄
\n문단 세번째줄</string>
```

---

## Theme / Style

- Theme은 `theme.xml`, Style은 `style.xml`에 정의
- 1회성 사용은 Style 정의 생략 가능
- 모든 style은 반드시 parent를 가짐

### 기본 규칙

```xml
<style name="Widget.Bottari.Button" parent="Widget.AppCompat.Button">
    ...
</style>
```

- parent 일부 수정 시 이름에 의도 반영

```xml
<style name="Theme.Bottari.Transparent" parent="Theme.Bottari">
    ...
</style>
```

### Base Style / Theme

```xml
<style name="Base.Theme" parent="..." />
<style name="Base.Theme.Transparent" parent="..." />

<style name="BottariTheme" parent="Base.Theme" />
<style name="BottariTheme.Transparent" parent="Base.Theme.Transparent" />
```
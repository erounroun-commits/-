# 웨이프로젝트 (WAYX임반장)

원래 `localStorage`만 사용하던 데이터를 Firestore로 실시간 동기화하도록 개선했습니다. 설정이 비어 있으면 기존처럼 로컬만 동작하고, 설정을 넣으면 여러 사용자가 같은 URL에서 데이터를 공유합니다.

## 설정 방법
`wayxim/index.html`와 `wayxim/way_im_manager_site_admin/index.html` 상단에 있는 설정에 Firebase 값을 넣어 주세요.

```html
<script>
  window.WP_FIREBASE_CONFIG = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_AUTH_DOMAIN",
    projectId: "YOUR_PROJECT_ID",
  };
</script>
```

입력하지 않으면 로컬 저장소로만 동작합니다. 값을 넣으면 다음 키들이 Firestore와 양방향 동기화됩니다.
- `wp_submissions` ⇄ `submissions` 컬렉션 (문서 ID: 제출번호 `no`)
- `wp_next_no` ⇄ `meta/next_no` 문서의 `value`
- `wp_name_to_code`/`wp_code_to_name` ⇄ `meta/name_code_maps`
- `wp_vendor_type_overrides` ⇄ `meta/vendor_type_overrides`

번호 발급은 충돌 방지를 위해 `next_no`를 블록 단위(기본 100개)로 예약합니다.

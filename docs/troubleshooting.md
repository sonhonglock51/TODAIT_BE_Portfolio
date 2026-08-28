# Troubleshooting

## 1. Course 저장 시 500 에러 발생

### 문제
`Course` 엔티티에서 `placeCount` 필드를 제거한 이후,
배포 환경에서 코스 저장 API 호출 시 500 에러가 발생했다.

### 원인
애플리케이션에서는 `placeCount`를 더 이상 저장하지 않도록 변경했지만,
배포 DB의 `course.place_count` 컬럼은 `NOT NULL` 상태로 남아 있었다.

Hibernate가 INSERT 시 해당 컬럼을 제외하면서
DB에서 `Field 'place_count' doesn't have a default value` 오류가 발생했다.

### 해결
```sql
ALTER TABLE course
DROP COLUMN place_count;
```
설계 판단

장소 개수는 course_place를 기준으로 계산하도록 변경하고,
course.place_count를 제거해 데이터의 단일 원천을 유지했다.

배운 점

애플리케이션의 엔티티 구조를 변경할 때는
코드뿐 아니라 실제 운영 DB 스키마도 함께 마이그레이션해야 한다.

## 2. 저장 코스 미리보기에서 첫 번째 장소가 누락되는 문제

### 문제
저장 코스 조회 시 장소 순서가 `1, 2, 3`이 아니라
`2, 3, 4`부터 노출되는 문제가 발생했다.

### 원인
미리보기 장소를 조회하는 과정에서
`PlaceRole.SELECTED`인 장소만 필터링하고 있었다.

기준 장소는 `PlaceRole.BASE`로 저장되어 있었기 때문에
1번 장소인 기준 장소가 미리보기 대상에서 제외되었다.

### 해결
`SELECTED` 역할만 필터링하던 로직을 제거하고,
코스에 포함된 장소를 방문 순서대로 조회한 뒤
미리보기 개수만큼 제한하도록 변경했다.

```java
List<PreviewPlaceResponse> previewPlaces =
        coursePlaces.stream()
                .limit(PREVIEW_PLACE_LIMIT)
                .map(this::toPreviewPlaceResponse)
                .toList();
```
설계 판단

미리보기의 목적은 특정 역할의 장소만 보여주는 것이 아니라,
사용자가 저장한 코스의 실제 방문 순서를 보여주는 것이므로
BASE, SELECTED 구분 없이 전체 코스 장소를 기준으로 조회하는 것이 적절하다고 판단했다.

배운 점

데이터의 역할을 구분하기 위한 필드가
조회 요구사항의 필터 조건과 항상 동일한 것은 아니다.

비즈니스 요구사항이 "선택한 장소"인지
"실제 코스 전체"인지 명확하게 구분한 뒤
필터링 조건을 적용해야 한다.
# Schema.org 이커머스 완전 스키마 가이드

## 👤 사용자 및 인증 관련

### Person (개인 사용자)

**용도:** 고객, 리뷰어, 담당자 등\
**주요 속성:** - `name`: 이름 - `email`: 이메일 - `telephone`:
전화번호 - `address`: 주소 - `birthDate`: 생년월일 - `gender`: 성별 -
`memberOf`: 소속 조직

### Organization (조직/기업)

**용도:** 판매자, 제조사, 배송업체 등\
**주요 속성:** - `name`: 조직명 - `url`: 웹사이트 - `logo`: 로고 -
`contactPoint`: 연락처 - `address`: 주소 - `foundingDate`: 설립일

------------------------------------------------------------------------

## 🔍 탐색 및 네비게이션

### BreadcrumbList (경로 탐색)

**용도:** 사이트 계층 구조 표시\
**주요 속성:** - `itemListElement`: 경로 항목들 - `numberOfItems`: 항목
수

### SiteNavigationElement (사이트 네비게이션)

**용도:** 메인 메뉴, 카테고리 메뉴\
**주요 속성:** - `name`: 메뉴명 - `url`: 링크 URL - `description`: 설명

### SearchAction (검색 기능)

**용도:** 사이트 내 검색 기능\
**주요 속성:** - `target`: 검색 결과 URL 패턴 - `query-input`: 검색 쿼리
파라미터

------------------------------------------------------------------------

## 🛍️ 상품 및 카탈로그

### Product (상품)

**용도:** 개별 상품 정보\
**주요 속성:** - `name`: 상품명 - `description`: 상품 설명 - `image`:
상품 이미지 - `brand`: 브랜드 - `sku`: 재고 코드 - `gtin`: 글로벌 상품
코드 - `category`: 카테고리 - `color`, `size`, `weight`: 물리적 속성 -
`model`: 모델명 - `manufacturer`: 제조사

### ProductGroup (상품 그룹)

**용도:** 색상/사이즈별 상품 그룹화\
**주요 속성:** - `name`: 그룹명 - `hasVariant`: 변형 상품들 -
`variesBy`: 변형 기준

### ProductCollection (상품 컬렉션)

**용도:** 세트 상품, 번들 상품\
**주요 속성:** - `name`: 컬렉션명 - `includesObject`: 포함된 상품들

### Brand (브랜드)

**용도:** 브랜드 정보\
**주요 속성:** - `name`: 브랜드명 - `logo`: 브랜드 로고 - `url`: 브랜드
웹사이트 - `description`: 브랜드 설명

### CategoryCode (카테고리 코드)

**용도:** 상품 분류 체계\
**주요 속성:** - `name`: 카테고리명 - `codeValue`: 카테고리 코드 -
`inCodeSet`: 코드 체계

------------------------------------------------------------------------

## 💰 가격 및 제안

### Offer (판매 제안)

**용도:** 개별 판매 조건\
**주요 속성:** - `price`: 가격 - `priceCurrency`: 통화 - `availability`:
재고 상태 - `itemCondition`: 상품 상태 - `seller`: 판매자 - `validFrom`,
`validThrough`: 유효 기간 - `priceValidUntil`: 가격 유효 기간 -
`eligibleRegion`: 판매 지역 - `warranty`: 보증 정보

### AggregateOffer (집계 제안)

**용도:** 여러 판매자 제안 집계\
**주요 속성:** - `lowPrice`: 최저가 - `highPrice`: 최고가 -
`offerCount`: 제안 수 - `offers`: 개별 제안들

### PriceSpecification (가격 명세)

**용도:** 상세한 가격 정보\
**주요 속성:** - `price`: 기본 가격 - `priceCurrency`: 통화 -
`valueAddedTaxIncluded`: 부가세 포함 여부 - `eligibleQuantity`: 적용
수량 - `minPrice`, `maxPrice`: 가격 범위

### UnitPriceSpecification (단위 가격)

**용도:** 단위당 가격 (kg당, 개당 등)\
**주요 속성:** - `price`: 단위 가격 - `unitCode`: 단위 코드 -
`unitText`: 단위 텍스트

------------------------------------------------------------------------

## 🛒 주문 및 거래

### Order (주문)

**용도:** 고객 주문 정보\
**주요 속성:** - `orderNumber`: 주문번호 - `orderDate`: 주문일 -
`orderStatus`: 주문 상태 - `customer`: 고객 정보 - `orderedItem`: 주문
상품 - `paymentMethod`: 결제 방법 - `billingAddress`: 청구 주소 -
`shippingAddress`: 배송 주소 - `confirmationNumber`: 확인 번호 -
`orderDelivery`: 배송 정보

### OrderItem (주문 항목)

**용도:** 주문 내 개별 상품\
**주요 속성:** - `orderedItem`: 주문 상품 - `orderQuantity`: 주문 수량 -
`orderItemNumber`: 항목 번호 - `orderItemStatus`: 항목 상태

### Invoice (청구서)

**용도:** 거래 청구서\
**주요 속성:** - `invoiceNumber`: 청구서 번호 - `dateIssued`: 발행일 -
`paymentDueDate`: 지불 기한 - `totalPaymentDue`: 총 지불 금액 -
`customer`: 고객 정보 - `provider`: 발행자

------------------------------------------------------------------------

## 💳 결제 관련

### PaymentMethod (결제 방법)

**용도:** 결제 수단\
**주요 속성:** - `name`: 결제 방법명 - `description`: 설명

### PaymentCard (결제 카드)

**용도:** 신용카드/직불카드\
**주요 속성:** - `name`: 카드명 - `cashBack`: 캐시백 여부 -
`contactlessPayment`: 비접촉 결제 여부

### PaymentService (결제 서비스)

**용도:** 온라인 결제 서비스\
**주요 속성:** - `name`: 서비스명 - `serviceType`: 서비스 유형

------------------------------------------------------------------------

## 🚚 배송 및 물류

### ParcelDelivery (택배 배송)

**용도:** 택배 배송 정보\
**주요 속성:** - `trackingNumber`: 운송장 번호 - `deliveryAddress`: 배송
주소 - `expectedArrivalFrom`: 예상 도착 시작일 - `expectedArrivalUntil`:
예상 도착 종료일 - `hasDeliveryMethod`: 배송 방법 - `provider`: 배송업체

### DeliveryMethod (배송 방법)

**용도:** 배송 방식\
**주요 속성:** - `name`: 배송 방법명 - `description`: 설명

### ShippingDeliveryTime (배송 시간)

**용도:** 배송 소요 시간\
**주요 속성:** - `handlingTime`: 처리 시간 - `transitTime`: 운송 시간 -
`cutoffTime`: 마감 시간

### DeliveryEvent (배송 이벤트)

**용도:** 배송 과정의 각 단계\
**주요 속성:** - `eventStatus`: 이벤트 상태 - `expectedArrivalFrom`:
예상 시간 - `location`: 위치

------------------------------------------------------------------------

## ⭐ 리뷰 및 평점

### Review (리뷰)

**용도:** 상품/서비스 리뷰\
**주요 속성:** - `reviewRating`: 평점 - `author`: 작성자 - `reviewBody`:
리뷰 내용 - `datePublished`: 작성일 - `itemReviewed`: 리뷰 대상

### Rating (평점)

**용도:** 평점 정보\
**주요 속성:** - `ratingValue`: 평점 값 - `bestRating`: 최고 평점 -
`worstRating`: 최저 평점 - `ratingExplanation`: 평점 설명

### AggregateRating (집계 평점)

**용도:** 여러 리뷰의 평점 집계\
**주요 속성:** - `ratingValue`: 평균 평점 - `reviewCount`: 리뷰 수 -
`bestRating`, `worstRating`: 평점 범위

------------------------------------------------------------------------

## 🏪 상점 및 비즈니스

### Store (상점)

**용도:** 일반 상점\
**주요 속성:** - `name`: 상점명 - `address`: 주소 - `telephone`:
전화번호 - `openingHours`: 영업시간 - `paymentAccepted`: 허용 결제 방법

### OnlineStore (온라인 상점)

**용도:** 온라인 쇼핑몰\
**주요 속성:** Store의 모든 속성 + 온라인 특화

### OnlineMarketplace (온라인 마켓플레이스)

**용도:** 다중 판매자 플랫폼\
**주요 속성:** - `name`: 마켓플레이스명 - `url`: 웹사이트 URL

### LocalBusiness (지역 비즈니스)

**용도:** 지역 기반 비즈니스\
**주요 속성:** Organization + 지역 특화

------------------------------------------------------------------------

## 🔧 고객 서비스 및 지원

### ContactPoint (연락처)

**용도:** 고객 서비스 연락처\
**주요 속성:** - `telephone`: 전화번호 - `email`: 이메일 -
`contactType`: 연락처 유형 - `availableLanguage`: 지원 언어 -
`hoursAvailable`: 이용 가능 시간

### ServiceChannel (서비스 채널)

**용도:** 고객 서비스 채널\
**주요 속성:** - `name`: 채널명 - `serviceType`: 서비스 유형 -
`availableLanguage`: 지원 언어

### FAQ (자주 묻는 질문)

**용도:** 고객 지원 FAQ\
**주요 속성:** - `name`: 질문 - `acceptedAnswer`: 답변 - `dateCreated`:
생성일

### HowTo (사용법)

**용도:** 상품 사용법, 가이드\
**주요 속성:** - `name`: 제목 - `description`: 설명 - `step`: 단계들 -
`totalTime`: 소요 시간

------------------------------------------------------------------------

## 🛡️ 보증 및 정책

### WarrantyPromise (보증 약속)

**용도:** 상품 보증 정보\
**주요 속성:** - `warrantyScope`: 보증 범위 - `durationOfWarranty`: 보증
기간

### MerchantReturnPolicy (반품 정책)

**용도:** 판매자 반품 정책\
**주요 속성:** - `returnPolicyCategory`: 반품 정책 유형 -
`merchantReturnDays`: 반품 가능 기간 - `returnMethod`: 반품 방법 -
`returnFees`: 반품 수수료

### RefundPolicy (환불 정책)

**용도:** 환불 정책\
**주요 속성:** - `refundType`: 환불 유형 - `merchantReturnDays`: 환불
가능 기간

------------------------------------------------------------------------

## 📅 이벤트 및 프로모션

### Event (이벤트)

**용도:** 세일, 프로모션 이벤트\
**주요 속성:** - `name`: 이벤트명 - `startDate`: 시작일 - `endDate`:
종료일 - `description`: 설명 - `offers`: 특별 제안

### SaleEvent (세일 이벤트)

**용도:** 할인 세일\
**주요 속성:** Event + 세일 특화 속성

### Offer 내 프로모션 속성

**용도:** 할인, 쿠폰 등\
**주요 속성:** - `priceSpecification`: 할인 가격 - `eligibleQuantity`:
적용 수량 - `validFrom`, `validThrough`: 유효 기간

------------------------------------------------------------------------

## 📦 구독 및 멤버십

### Subscription (구독)

**용도:** 정기 구독 서비스\
**주요 속성:** - `name`: 구독명 - `price`: 구독료 - `billingPeriod`:
청구 주기

### MembershipProgram (멤버십 프로그램)

**용도:** 고객 멤버십\
**주요 속성:** - `name`: 프로그램명 - `membershipPointsEarned`: 적립
포인트 - `programMembership`: 멤버십 정보

------------------------------------------------------------------------

## 📋 목록 및 컬렉션

### ItemList (아이템 목록)

**용도:** 상품 목록, 카테고리 목록\
**주요 속성:** - `itemListElement`: 목록 항목들 - `itemListOrder`: 정렬
순서 - `numberOfItems`: 항목 수

### OfferCatalog (제안 카탈로그)

**용도:** 상품 카탈로그\
**주요 속성:** - `name`: 카탈로그명 - `itemListElement`: 카탈로그 항목들

------------------------------------------------------------------------

## 📄 문서 및 정보

### DigitalDocument (디지털 문서)

**용도:** 매뉴얼, 사양서 등\
**주요 속성:** - `name`: 문서명 - `description`: 설명 -
`encodingFormat`: 파일 형식 - `contentUrl`: 다운로드 URL

### WebPage (웹페이지)

**용도:** 상품 페이지, 카테고리 페이지\
**주요 속성:** - `name`: 페이지 제목 - `description`: 페이지 설명 -
`mainEntity`: 주요 엔티티

------------------------------------------------------------------------

이러한 스키마들을 조합하여 이커머스 웹사이트의 모든 측면을 구조화된
데이터로 표현할 수 있으며, 이를 통해 검색 엔진 최적화(SEO)와 사용자
경험을 크게 향상시킬 수 있습니다.

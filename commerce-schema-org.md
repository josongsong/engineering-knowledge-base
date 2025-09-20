
# Schema.org 이커머스 스키마 가이드 (검증된 필드/설명 포함)

> 본 문서는 **Schema.org v29.3 기준(2025‑09‑04)**의 문서를 확인해 전자상거래에 직접적으로 쓰이는 타입과 속성을 요약한 레퍼런스입니다. 각 속성 설명은 원문을 축약·재서술했으며, 전체 목록은 schema.org에 상주합니다.

---

## 0) 공통: 재사용 엔티티

### PostalAddress
- **streetAddress** · 주소 라인
- **addressLocality** · 시/군/구
- **addressRegion** · 주/도
- **postalCode** · 우편번호
- **addressCountry** · ISO 국가 또는 텍스트

### ContactPoint
- **telephone** · 전화
- **email** · 이메일
- **contactType** · "customer support" 등 연락처 유형
- **availableLanguage** · 지원 언어 (언어/텍스트)
- **hoursAvailable** · 응대 시간

### PropertyValue (추가 속성)
- **name** · 속성명
- **value** · 값(자유 형식)
- **valueReference** · 참조값(선택)

---

## 1) 사용자/조직

### Person
- **name**, **givenName**, **familyName**
- **email**, **telephone**
- **address** (PostalAddress)
- **birthDate**, **gender**
- **memberOf** (Organization)

### Organization
- **name**, **url**, **logo**
- **address** (PostalAddress)
- **contactPoint** (ContactPoint 또는 리스트)
- **sameAs** · 외부 프로필 URL
- **foundingDate**
- **brand**/**makesOffer**/**offers** 등(상황에 따라)

---

## 2) 탐색/검색

### BreadcrumbList + ListItem
- **itemListElement** · `ListItem[]`
- `ListItem.position` · 순서 (필수)
- `ListItem.item` · 링크 대상(WebPage/Thing)
- `ListItem.name` · 표시명

### SearchAction (보통 WebSite와 함께)
- **target** · 결과 URL 패턴(예: `/search?q={search_term_string}`)
- **query-input** · `required name=search_term_string`

---

## 3) 상품/카탈로그

### Product
- **name**, **description**, **image**
- **sku** · 내부 재고코드
- **mpn**/**productID** (선택)
- **gtin8/gtin12/gtin13/gtin14** · GTIN 계열
- **brand** (Brand/Organization/Text)
- **model** (ProductModel/Text)
- **category** (URL/Text)
- **color**, **size** (또는 SizeSpecification), **material**, **pattern**
- **weight/width/height/depth** (QuantitativeValue)
- **additionalProperty** (PropertyValue[])
- **isRelatedTo/isSimilarTo** (Product/Service)
- **itemCondition** (OfferItemCondition, 보통 Offer 쪽에 위치)
- **aggregateRating** (AggregateRating)
- **review** (Review[])
- **offers** (Offer/ AggregateOffer)

### ProductGroup (변형 그룹)
- **name**
- **hasVariant** (Product[] 또는 하위 변형)
- **variesBy** · 변형 기준(권장: `https://schema.org/color`, `size`, `material`, `pattern`, `suggestedGender`, `suggestedAge`)

### ProductCollection
- **name**, **description**
- **includesObject** · 포함 상품/그룹

### Brand
- **name**, **url**, **logo**, **description**

### CategoryCode
- **name** · 카테고리명
- **codeValue** · 코드
- **inCodeSet** · 코드 체계(URL/Text)

### ItemList (상품 리스트/PLP 등)
- **itemListElement** · `ListItem[] | Thing[]`
- **itemListOrder**
- **numberOfItems**

---

## 4) 가격/제안

### Offer
- **price**, **priceCurrency**
- **priceValidUntil** (선택)
- **availability** (ItemAvailability)
- **itemCondition** (OfferItemCondition)
- **url** · 해당 오퍼 URL
- **seller** (Organization/Person)
- **businessFunction** · 판매/대여 등
- **validFrom / validThrough** · 오퍼 유효기간
- **eligibleQuantity** (QuantitativeValue)
- **eligibleRegion** (GeoShape/Place/Text)
- **priceSpecification** (아래 하위 스펙으로 세분)
- **shippingDetails** (OfferShippingDetails[])
- **hasMerchantReturnPolicy** (MerchantReturnPolicy)
- **warranty** (WarrantyPromise)

### AggregateOffer
- **lowPrice**, **highPrice**, **offerCount**
- **priceCurrency**
- **offers** (Offer[])

### PriceSpecification (상세 가격 스펙; 추상)
- **price**, **priceCurrency**
- **valueAddedTaxIncluded**
- **minPrice / maxPrice**
- **eligibleQuantity**

#### UnitPriceSpecification (단가)
- **price**
- **priceCurrency**
- **unitCode**/**unitText**

#### DeliveryChargeSpecification (배송비)
- **appliesToDeliveryMethod**
- **areaServed**
- **price**, **priceCurrency**

#### CompoundPriceSpecification (복합가)
- 하위 `priceComponent`들 결합

### OfferShippingDetails (배송 정책·지역별 요금/리드타임)
- **shippingRate** (MonetaryAmount | ShippingRateSettings)
- **shippingDestination** (DefinedRegion/GeoShape/Place)
- **deliveryTime** (ShippingDeliveryTime)
- **transitTime / handlingTime** (QuantitativeValue/Duration)
- **shippingLabel** (구분 라벨)
- **shippingSettingsLink** (ShippingRateSettings URL)

### ShippingDeliveryTime
- **handlingTime** · 준비/처리 시간
- **transitTime** · 운송 시간
- **cutoffTime** · 당일 마감 시간

### MerchantReturnPolicy
- **returnPolicyCategory**
- **merchantReturnDays**
- **returnMethod**
- **returnFees**
- **returnShippingFeesAmount** (MonetaryAmount)

### WarrantyPromise
- **durationOfWarranty**
- **warrantyScope**

---

## 5) 주문/거래

### Order
- **orderNumber**, **orderDate**
- **orderStatus** (OrderStatus)
- **customer** (Person/Organization)
- **merchant**/**broker** (선택)
- **acceptedOffer** (Offer | Offer[])
- **orderedItem** (OrderItem | Product | Service)
- **billingAddress**, **shippingAddress** (PostalAddress)
- **paymentMethod**/**paymentMethodId**
- **paymentDue**/**paymentDueDate** (선택)
- **confirmationNumber**
- **orderDelivery** (ParcelDelivery | ParcelDelivery[])

### OrderItem (주문 라인)
- **orderItemNumber**
- **orderQuantity**
- **orderItemStatus**
- **orderedItem** (Product/Service/OrderItem)
- **acceptedOffer** (Offer)
- **seller**/**orderDelivery** (선택)

### Invoice
- **invoiceNumber**
- **dateIssued**
- **paymentDueDate**
- **totalPaymentDue** (MonetaryAmount)
- **customer**/**provider**

---

## 6) 배송/물류

### ParcelDelivery
- **trackingNumber** (운송장 번호)
- **trackingUrl**
- **deliveryAddress**/**originAddress** (PostalAddress)
- **hasDeliveryMethod** (DeliveryMethod)
- **deliveryStatus** (DeliveryEvent)
- **expectedArrivalFrom / expectedArrivalUntil**
- **provider** (Organization | Person)
- **itemShipped** (Product)

### DeliveryEvent
- **eventStatus**
- **location** (Place)
- **expectedArrivalFrom / expectedArrivalUntil**

### DeliveryMethod (열거)
- 예: `OnSitePickup`, `LockerDelivery`, `ParcelService` 등

---

## 7) 리뷰/평점

### Review
- **author** (Person/Organization)
- **reviewBody**
- **datePublished**
- **itemReviewed** (Product 등)
- **reviewRating** (Rating)

### Rating
- **ratingValue**
- **bestRating / worstRating**
- **ratingExplanation** (선택)

### AggregateRating
- **ratingValue** (평균)
- **reviewCount / ratingCount**
- **bestRating / worstRating**

---

## 8) 상점/페이지

### Store / OnlineStore / OnlineMarketplace / LocalBusiness
- **name**, **url**, **image**
- **address**, **telephone**
- **openingHours**
- **paymentAccepted**

### WebPage / WebSite
- **name**, **description**
- **mainEntity** (페이지의 핵심 엔티티)
- (검색 전용) **potentialAction**: `SearchAction`

---

## 권장 모델링 팁

- **Product → offers → Offer → shippingDetails/hasMerchantReturnPolicy** 구조를 표준으로 사용하십시오.
- **PLP/카테고리**는 `ItemList` + `ListItem`(`position` 필수)로 마크업하십시오.
- **변형 상품**은 `ProductGroup.variesBy`와 `hasVariant`로 모델링하고, 변형 식별 속성은 **정규 URL**(예: `https://schema.org/color`)로 기입하십시오.
- 세부 스펙은 `additionalProperty(PropertyValue[])`로 확장하고, 동일 스펙을 **QuantitativeValue**(단위/값)로 구조화하면 재사용성이 높습니다.

---

## 예시: PDP 최소 구성(JSON‑LD, 발췌)

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Vitamin C Serum 30ml",
  "image": ["https://cdn.example.com/sku123.jpg"],
  "sku": "SKU-123",
  "gtin13": "0123456789012",
  "brand": {"@type": "Brand", "name": "GlowCo"},
  "aggregateRating": {"@type": "AggregateRating", "ratingValue": "4.6", "reviewCount": 128},
  "offers": {
    "@type": "Offer",
    "url": "https://shop.example.com/p/sku-123",
    "price": "29.99",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock",
    "shippingDetails": [{
      "@type": "OfferShippingDetails",
      "shippingRate": {"@type": "MonetaryAmount", "value": "5.00", "currency": "USD"},
      "shippingDestination": {"@type": "DefinedRegion", "addressCountry": "US"},
      "deliveryTime": {"@type": "ShippingDeliveryTime", "transitTime": "P2D"}
    }],
    "hasMerchantReturnPolicy": {
      "@type": "MerchantReturnPolicy",
      "returnPolicyCategory": "https://schema.org/MerchantReturnFiniteReturnWindow",
      "merchantReturnDays": 30,
      "returnFees": "https://schema.org/FreeReturn"
    }
  }
}
```

---

### 변경 이력
- 2025‑09‑20: v1 최초 작성 (Schema.org v29.3 확인 반영)

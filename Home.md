<상품마스터>
=====================================================================================
컬럼명
-------------------------------------------------------------------------------------
* ITEM_ID
* SELLER_ID
* ITEM_CODE
* ITEM_USER_CODE
* ITEM_NAME
* ITEM_SUMMARY
* ITEM_DATA_TYPE
* ITEM_TYPE
* ITEM_NEW_FLAG
* ITEM_LABEL
* ITEM_TYPE1
* ITEM_TYPE2
* ITEM_TYPE3
* ITEM_TYPE4
* ITEM_TYPE5
* ITEM_TYPE6
* ITEM_TYPE7
* ITEM_TYPE8
* ITEM_TYPE9
* ITEM_TYPE10
* PRIVATE_TYPE
* DISPLAY_FLAG
* MINOR_ALLOW_FLAG
* ORIGIN_COUNTRY
* MANUFACTURER
* BRAND_ID
* BRAND
* COLOR
* WEIGHT
* NONMEMBER_ORDER_TYPE
* TAX_TYPE
* COMMISSION_TYPE
* COMMISSION_RATE
* PRICE_CRITERIA
* ITEM_PRICE
* COST_PRICE
* SUPPLY_PRICE
* SALE_PRICE
* SALE_PRICE_NONMEMBER_FLAG
* SALE_PRICE_NONMEMBER
* SPOT_FLAG
* SPOT_DATE_TYPE
* SPOT_TYPE
* SPOT_APPLY_GROUP
* SPOT_DISCOUNT_AMOUNT
* SPOT_START_DATE
* SPOT_END_DATE
* SPOT_START_TIME
* SPOT_END_TIME
* SPOT_WEEK_DAY
* SALE_POINT
* SELLER_DISCOUNT_FLAG
* SELLER_DISCOUNT_TYPE
* SELLER_DISCOUNT_AMOUNT
* SELLER_POINT_FLAG
* SOLD_OUT
* STOCK_FLAG
* STOCK_QUANTITY
* STOCK_CODE
* STOCK_SCHEDULE_AUTO_FLAG
* STOCK_SCHEDULE_TYPE
* STOCK_SCHEDULE_DATE
* STOCK_SCHEDULE_TEXT
* ORDER_MIN_QUANTITY
* ORDER_MAX_QUANTITY
* SALE_QUANTITY
* ITEM_OPTION_FLAG
* ITEM_OPTION_TYPE
* ITEM_OPTION_TITLE1
* ITEM_OPTION_TITLE2
* ITEM_OPTION_TITLE3
* ITEM_ADDITION_FLAG
* FREE_GIFT_FLAG
* FREE_GIFT_NAME
* ITEM_KEYWORD
* ITEM_NOTICE_CODE
* ITEM_IMAGE
* TEAM
* OPENTIME
* BASE_ITEM
* OTHER_FLAG
* RECOMMEND_FLAG
* RELATION_ITEM_DISPLAY_TYPE
* DELIVERY_COMPANY_ID
* DELIVERY_COMPANY_NAME
* DELIVERY_TYPE
* SHIPMENT_ID
* SHIPMENT_GROUP_CODE
* SHIPMENT_RETURN_TYPE
* SHIPMENT_RETURN_ID
* SHIPPING_TYPE
* SHIPPING_GROUP_CODE
* SHIPPING
* SHIPPING_FREE_AMOUNT
* SHIPPING_ITEM_COUNT
* SHIPPING_EXTRA_CHARGE1
* SHIPPING_EXTRA_CHARGE2
* SHIPPING_RETURN
* ITEM_RETURN_FLAG
* HITS
* SEO_TITLE
* SEO_INDEX_FLAG
* SEO_KEYWORDS
* SEO_DESCRIPTION
* SEO_HEADER_CONTENTS1
* SEO_THEMAWORD_TITLE
* SEO_THEMAWORD_DESCRIPTION
* MD_ID
* MD_NAME
* COUPON_USE_FLAG
* DATA_STATUS_MESSAGE
* DATA_STATUS_CODE
* UPDATED_USER_ID
* UPDATED_DATE
* CREATED_USER_ID
* CREATED_DATE
* FRONT_DISPLAY_FLAG
* ERP_EXCEPTION_TYPE
* ITEM_NUMBE
* ITEM_SALE_STATUS_TEXT
* NOINDEX_YN
* SAP_STOCK_CODE
* PRODUCT_GROUP
* SOLD_OUT2
* INSTALL_PROCESS_CONTENT
* INSTALL_PROCESS_CONTENT_MOBILE
* SELF_CHECK_LIST_CONTENT
* SELF_CHECK_LIST_CONTENT_MOBILE
* ITEM_OPTION_TITLE4
* CARE_ITEM_YN
* LIVE_ITEM_YN
* RENTAL_INFO_CONTENT
* RENTAL_INFO_CONTENT_MOBILE
* RENTAL_ITEM_YN
* SIMPLE_CONSULT_YN
* RENTAL_PRICE
* RENTAL_PRICE_INFO_CONTENT
* RENTAL_PRICE_INFO_CONTENT_MOBILE
* RENTAL_CARDBENEFIT_PRICE
* DISPLAY_START_DATETIME
* DISPLAY_END_DATETIME
=====================================================================================

=====================================================================================
속성명
-------------------------------------------------------------------------------------
* 상품ID
* 판매자ID
* 상품코드
* "고객사 상품코드
* (입점쇼핑몰에서는 사용하지 않음)"
* 상품명
* 상품 간단 설명
* 상품 데이터 형태 (1: 일반상품, 2: 추가구성상품)
* 상품구분 (1:일반상품, 2:사업자상품)
* 상품유형 - 신상품 (Y:신상품, N: 일반상품)
* 상품라벨 (0:없음, 2:NEW, 3:SALE, 4:사기) - 사용안함
* 상품유형 - 무료배송 (1:선택)
* 상품유형 - 대금상환 (1:선택)
* 상품유형 - 신상품 (1:선택) - 사용안함.
* 상품유형 - 추천상품 (1:선택)
* 상품유형 - 스테디셀러 상품 (1:선택)
* 상품유형 - 1: 본사상품, 2:대리점상품, 3: 입점상품
* 상품유형- 정기결제유무 Y : 정기결제, N : 일반결제
* 상품 유형 8 - 사용X
* 상품 유형 9 - 사용X
* 상품 유형 10 - 사용X
* 전용상품 (00: 전체, 01:로그인전용 + COMMON_CODE > ITEM_PRIVATE_TYPE)
* 공개여부 (Y:공개, N:비공개)
* 미성년자 구매 가능여부 (Y:구매가능, N:구매불가)
* 원산지
* 제조사
* 브랜드ID (NULL: 자사제품, 기타: 타사제품) 
* 브랜드
* 색상
* 상품 무게
* 비회원 구매 구분 (1:가능, 2: 가격표시안됨, 3:상세페이지 접근불가)
* 부과세면세여부 (1:과세, 2:면세)
* 수수료설정 (1:입점업체 수수료로 설정, 2: 상품별 수수료로 설정)
* 수수료율
* 가격 입력 기준 (1: 공급가기준-수수료자동입력, 2: 수수료기준-공급가 자동입력)
* 정가
* 원가
* 공급가
* 판매가(회원)
* 비회원 판매가 별도 적용 여부 (Y: 적용, N: 미적용)
* 판매가 (비회원)
* 스팟 판매 여부 (Y: 사용, N:사용안함)
* 스팟 기간 구분 (1: 시점, 2:기간)
* 스팟 판매 구분 (1.운영자 할인, 2: 판매자 할인)
* 스팟 적용 그룹 (적용할 회원그룹코드 - 미입력시 전체 회원적용)
* 스팟 판매 할인금액 (스팟상품) - SPOT_DISCOUNT_AMOUNT
* 스팟 판매 시작일
* 스팟 판매 종료일
* 스팟 판매 시작시간
* 스팟 판매 종료 시간
* 스팟 판매 요일
* 판매포인트 (포인트상품)
* 판매자 부담 할인 여부 (Y:사용, N:사용안함)
* 할인구분 (1:금액, 2:비율)
* 할인금액(율)
* 판매자 포인트(상품별 포인트) 지급 여부 (Y: 사용, N: 사용안함)
* 품절 여부 (0:정상, 1: 품절)
* 재고 연동 유무(Y:연동, N:연동안함-무제한)
* 재고수량
* 재고관리코드 (판매자관리코드)
* 재입고 자동 설정 (Y:설정, N:설정안함)
* 재입고 예정 표시 방법 ('':없음? date:날짜, text:텍스트)
* 재입고 날짜
* 재입고 예정 텍스트
* 최소 주문 수량
* 최대 주문 수량
* 판매 수량
* 상품옵션 사용유무 (Y:사용, N:사용안함)
* 상품 옵션 타입 (S:선택형, S2:조합형, S3:3개조합형, T:텍스트형)
* 옵션명1
* 옵션명2
* 옵션명3
* 추가구성 사용 (Y:사용, N:사용안함)
* 사은품 여부 (Y:사용, N:사용안함)
* 사은품명
* 검색어
* 상품정보고시 유형 코드
* 상품대표이미지
* 소속팀
* 신상품 공개일시 (신상품, 공개인 경우 최초1회 등록됨)
* 기본상품?
* 자사/타사 (1:자사, 2:타사)
* 추천상품 포함여부 (Y:포함, N:포함하지않음)
* 관련상품 표시 방법 (1:동일 카테고리 자동, 2:직접선택)
* 택배사 ID
* 택배사명
* 배송구분 (1:본사배송, 2:업체배송)
* 출고지ID
* 배송정책 묶음배송 기준 코드
* 반송지 구분 (1:본사반송, 2:업체반송)
* 반송지ID
* 배송비 구분 (1: 무료배송, 2: 판매자조건부, 3:출고지조건부, 4:상품조건부, 5:개당배송비, 6:고정배송비)
* 묶음기준 코드
* 배송비
* 조건부 무료배송 금액
* 개당배송비 부과 시 기준 상품 수량 (n개 당 얼마)
* 제주도 추가 배송비
* 도서산간 추가 배송비
* 반품/교환 배송비 (편도기준금액)
* 반품 가능여부 (Y/N)
* 조회수
* 브라우저 타이틀
* "메타 로봇 INDEX여부
* (Y:인덱스시킴, N: meta-noindex)"
* 메타 키워드
* 메타 설명
* H1
* 테마워트 타이틀
* 테마워드 내용
* 담당MD
* 담당MD명
* 쿠폰 사용 가능 여부 (Y : 사용가능)
* 데이터 상태 메세지
* 데이터 상태코드 (1: 정상, 20:등록신청, 21: 등록반려, 30:수정신청, 31: 수정반려, 40: 삭제신청, 41:삭제 반려, 90:판매종료, 99:삭제)
* 회원ID
* 수정일
* 회원ID
* 등록일
* 사용자 화면(전시관리) 쪽에 노출여부
* erp연동정보
* 사용X
* 상품 상태 TEXT
* 인덱스 여부
* SAP 연동을 위한 SAP제품코드
* 제품 그룹표시
* 1:일시 품절
* 설치프로세스
* 설치프로세스(모바일)
* 셀프체크리스트
* 셀프체크리스트(모바일)
* 옵션명4
* Y:케어서비스 상품 
* LIVE_ITEM_YN
* RENTAL_INFO_CONTENT
* RENTAL_INFO_CONTENT_MOBILE
* RENTAL_ITEM_YN
* SIMPLE_CONSULT_YN
* RENTAL_PRICE
* RENTAL_PRICE_INFO_CONTENT
* RENTAL_PRICE_INFO_CONTENT_MOBILE
* RENTAL_CARDBENEFIT_PRICE
* DISPLAY_START_DATETIME
* DISPLAY_END_DATETIME
=====================================================================================
















































































































































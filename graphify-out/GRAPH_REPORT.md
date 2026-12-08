# Graph Report - shahlik  (2026-12-08)

## Corpus Check
- 281 files · ~1,517,072 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 2026 nodes · 5187 edges · 116 communities (106 shown, 10 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 235 edges (avg confidence: 0.54)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `3b4093c7`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- addon/api.ts
- UI Layout Components
- NPM Dependencies
- TS Config Tooling
- Figma Make Stack
- Sushi Catalog UI
- Meal Add-ons UI
- Checkout Flow UI
- package.json
- Frontpad API
- Logo Variant B
- Logo Transparent
- 3. Зона кода — шаги
- Logo Black Variant
- Brand Typography
- Brand Logo Core
- Brand Color Palette
- Vite Figma Plugins
- FloatingActions.tsx
- product/api.ts
- ProductEditor.tsx
- gen-glass-noise.mjs
- cn
- HomePage.tsx
- category/api.ts
- cn.ts
- StickyBar.tsx
- order/model.ts
- FloatingActions.tsx
- useCategories
- order/api.ts
- customer/api.ts
- banner/api.ts
- addon/api.ts
- order/model.ts
- articles.ts
- MobileTabBar.tsx
- HomePage.tsx
- MobileHome.tsx
- TagFilters.tsx
- webhook.js
- pb.ts
- package.json
- AdminSidebar.tsx
- CustomerDrawer.tsx
- order/model.ts
- @radix-ui/react-slot
- HomePage.tsx
- router.tsx
- ProductCard.tsx
- @radix-ui/react-slot
- sonner
- @tanstack/react-query
- Sparkline.tsx
- CouponForm.tsx
- SettingsSection.tsx
- invalidateProductRatings
- send.js
- banner-image-field.tsx
- jobs.js
- http.js
- AddonForm.tsx
- loginWithOAuth
- MobileHome.tsx
- useCatalogScrollSpy.ts
- DesktopHome.tsx
- StickyBar.tsx
- sync.js
- CartLineRow.tsx
- category/api.ts
- account.tsx
- files.ts
- getAccount
- NutritionHint.tsx
- router.tsx
- lucide-react
- localOrders.ts
- a
- CategoryForm.tsx
- mapFrontpadSettings
- cn.ts
- settings/model.ts
- copy-vkid-sdk.mjs
- CartLineRow.tsx
- lib/format.ts
- VitrineScroll.tsx
- crud.ts
- NutritionHint.tsx
- gen-pwa-icons.mjs
- react
- @radix-ui/react-slot
- banner-image-field.tsx
- inspect-vk-sdk.mjs
- deploy.sh
- RegistrationBonusModal.tsx
- @radix-ui/react-tooltip
- react-dom
- addons.ts
- react-easy-crop
- vk-sdk-cdn.ts
- formatPrice
- localOrders.ts
- react
- react-router-dom
- ProductsSection
- sonner
- tailwind-merge

## God Nodes (most connected - your core abstractions)
1. `cn()` - 162 edges
2. `formatPrice()` - 53 edges
3. `Button()` - 48 edges
4. `ProductEditor()` - 29 edges
5. `Input()` - 25 edges
6. `useAccount()` - 24 edges
7. `useCategories()` - 24 edges
8. `pb` - 23 edges
9. `n()` - 22 edges
10. `useCartTotals()` - 22 edges

## Surprising Connections (you probably didn't know these)
- `Logo CMYK` --conceptually_related_to--> `figma-make-app`  [AMBIGUOUS]
  temp/логотип/лого CMYK.pdf → AGENTS.md
- `Logo RGB` --conceptually_related_to--> `figma-make-app`  [AMBIGUOUS]
  temp/логотип/лого RGB.pdf → AGENTS.md
- `toArrayLike()` --indirect_call--> `a()`  [INFERRED]
  pb_hooks/lib/order.js → apps/shashlik-web/public/vk/vkid-sdk.js
- `toArray()` --indirect_call--> `a()`  [INFERRED]
  pb_hooks/lib/sync.js → apps/shashlik-web/public/vk/vkid-sdk.js
- `buildSizes()` --indirect_call--> `minPrice()`  [INFERRED]
  apps/shashlik-web/scripts/sync-products-from-cash.mjs → apps/shashlik-web/src/entities/product/lib.ts

## Import Cycles
- None detected.

## Communities (116 total, 10 thin omitted)

### Community 0 - "addon/api.ts"
Cohesion: 0.19
Nodes (16): fetchSizeTemplates(), mapSizeTemplate(), seedFallback(), SizeTemplateInput, sizeTemplateKeys, sizeTemplateMutations, SizeTemplateRecord, useCreateSizeTemplate() (+8 more)

### Community 1 - "UI Layout Components"
Cohesion: 0.10
Nodes (30): adminReviewKeys, buildOrdersFilter(), createOrder(), CreateOrderInput, CreateReviewInput, fetchAdminReviews(), fetchMyOrders(), fetchOrderById() (+22 more)

### Community 2 - "NPM Dependencies"
Cohesion: 0.09
Nodes (23): devDependencies, sharp, tailwindcss, @tailwindcss/vite, tw-animate-css, @types/node, @types/react, @types/react-dom (+15 more)

### Community 3 - "TS Config Tooling"
Cohesion: 0.07
Nodes (26): compilerOptions, allowImportingTsExtensions, isolatedModules, jsx, lib, module, moduleResolution, noEmit (+18 more)

### Community 4 - "Figma Make Stack"
Cohesion: 0.14
Nodes (16): src/App.tsx, Default component exports, Figma Make, figma-make-app, src/index.css, index.html, src/main.tsx, oxfmt (+8 more)

### Community 5 - "Sushi Catalog UI"
Cohesion: 0.17
Nodes (14): BANNER_ASPECT_RATIO, canvasToBlob(), compressImage(), CompressOptions, loadImage(), canvasToBlob(), CropArea, cropImageToFile() (+6 more)

### Community 6 - "Meal Add-ons UI"
Cohesion: 0.22
Nodes (14): useFrontpadStockArticles(), articleConflictMessage(), ArticleExclude, ArticleRef, cellLabel(), collectArticleConflicts(), isExcludedCell(), priceOf() (+6 more)

### Community 7 - "Checkout Flow UI"
Cohesion: 0.11
Nodes (18): API-правила (PB Rules), Env / инфра, `pb_hooks` (JSVM), TASK_DB — подключение PocketBase (сайт + админка) с прицелом на Frontpad, Архитектура, Зона БД — делаю сам (PocketBase Admin UI, `pb_hooks`, env), Зона кода — делает агент (после того как коллекции выше созданы), Коллекции (имена полей = 1:1 с `entities/*/model.ts`, где возможно) (+10 more)

### Community 8 - "package.json"
Cohesion: 0.10
Nodes (21): dependencies, class-variance-authority, clsx, lenis, motion, @radix-ui/react-dialog, @radix-ui/react-popover, @radix-ui/react-slot (+13 more)

### Community 10 - "Frontpad API"
Cohesion: 0.33
Nodes (11): API Frontpad, change_status webhook, get_certificate, get_client, get_products, get_stops, new_order, Product article (артикул) (+3 more)

### Community 11 - "Logo Variant B"
Cohesion: 0.31
Nodes (10): Decorative banner frame, Шашлыковский, EST. 2024, Grilled-meat food brand, Шашлыковский logo B (no background), Logo variant B transparent, Bearded chef mascot, White line-art monochrome (+2 more)

### Community 12 - "Logo Transparent"
Cohesion: 0.27
Nodes (10): Шашлыковский, Orange-black-red palette, EST. 2024, Grilled-meat food brand, Шашлыковский logo without background, Bearded chef mascot, Orange decorative plaque, Shashlik skewers (+2 more)

### Community 13 - "3. Зона кода — шаги"
Cohesion: 0.07
Nodes (27): 1. Инварианты (нарушение = баг), 2.1 Правки существующих коллекций, 2.2 Новые коллекции, 2.3 Правила доступа (PB Rules), 2.4 `pb_hooks`, 2. Зона БД — делает владелец, 3. Зона кода — шаги, 4. Карта файлов (что открывать под задачу) (+19 more)

### Community 14 - "Logo Black Variant"
Cohesion: 0.31
Nodes (9): Шашлыковский, Decorative plaque, EST. 2024, Grilled-meat food brand, Шашлыковский black logo (no background), Bearded chef mascot, Monochrome black variant, Shashlik skewers (+1 more)

### Community 15 - "Brand Typography"
Cohesion: 0.39
Nodes (8): Шашлыковский, EST. 2024, Akademische schmalfette, MisterK, Script + condensed serif pairing, Шашлыковский logo specimen, ШРИФТЫ, ШРИФТЫ — brand typography specimen

### Community 16 - "Brand Logo Core"
Cohesion: 0.52
Nodes (7): Шашлыковский, EST. 2024, Grilled-meat food brand, Шашлыковский brand logo, Bearded chef mascot, Orange decorative banner, Shashlik skewers

### Community 17 - "Brand Color Palette"
Cohesion: 0.47
Nodes (6): черный, Orange #EF7F1A, Brand color palette, Red #C30D0E, белый, RGB/HEX/CMYK dual specs

### Community 20 - "FloatingActions.tsx"
Cohesion: 0.05
Nodes (66): CategoryIcon(), Props, ORDER_STATUSES, applyPricesJobKeys, asNumberList(), asStatusMap(), asStringList(), enqueueApplyPricesJob() (+58 more)

### Community 21 - "product/api.ts"
Cohesion: 0.07
Nodes (26): 1. env процесса `pocketbase` (systemd unit, `Environment=`), 2. Правки коллекций в `/_/` (и синхронно в `Tasks/schema.json`), 3. Rate limits PocketBase (`/_/` → Settings → Rate limits), 4. Настройки Frontpad (оператор), 5. Деплой `pb_hooks`, TASK_inter — интеграция с кассой Frontpad (боевая), Зона БД / инфры — делает владелец, агент не трогает, Зона кода — агент (+18 more)

### Community 22 - "ProductEditor.tsx"
Cohesion: 0.13
Nodes (22): buildSeries(), buildTopProducts(), countByFilter(), DashboardData, dashboardKeys, DashboardSection(), dayKey(), fetchDashboard() (+14 more)

### Community 23 - "gen-glass-noise.mjs"
Cohesion: 0.17
Nodes (14): channelX, channelY, chunk(), crc32(), encodePng(), filterScanlines(), fractal(), makeRandom() (+6 more)

### Community 24 - "cn"
Cohesion: 0.17
Nodes (19): CreateStaffInput, fetchStaff(), mapStaff(), mapStaffRequired(), staffKeys, StaffMember, staffMutations, StaffRecord (+11 more)

### Community 25 - "HomePage.tsx"
Cohesion: 0.20
Nodes (20): applyClientData(), backfillOrders(), bindPhoneToUser(), bonusFromCustomer(), createCustomer(), ensureCustomer(), fetchClientFromCash(), findAppUserByPhone() (+12 more)

### Community 26 - "category/api.ts"
Cohesion: 0.06
Nodes (29): pocketbase, auth(), buildCompositionByVariant(), compositionBySlug, formatComposition(), nutritionBySlug, pb, repoRoot (+21 more)

### Community 27 - "cn.ts"
Cohesion: 0.17
Nodes (13): clampScroll(), Edges, EdgeSide, prefersReducedMotion(), readEdges(), stepScrollLeft(), useScrollEdgeCues(), Glass() (+5 more)

### Community 28 - "StickyBar.tsx"
Cohesion: 0.12
Nodes (25): useCustomerLedger(), buildCustomersFilter(), buildCustomersSort(), customerKeys, customerMutations, CustomerRecord, CustomersPageParams, CustomersPageResult (+17 more)

### Community 30 - "FloatingActions.tsx"
Cohesion: 0.17
Nodes (20): addonMutations, AddonRecord, CreateAddonInput, createBody(), fetchAddonById(), fetchAddons(), fetchAddonsByKind(), fetchExtras() (+12 more)

### Community 31 - "useCategories"
Cohesion: 0.13
Nodes (25): accountKeys, addAddress(), BonusResponse, loginWithVkId(), normalizeClientPhone(), openYandexOAuthPopup(), persistRecord(), phoneFromYandexMeta() (+17 more)

### Community 32 - "order/api.ts"
Cohesion: 0.21
Nodes (17): calcBonusSpendCap(), calcCartEarn(), calcLineEarn(), clampPercent(), EarnLineInput, resolveEarnPercent(), useCreateOrder(), PaymentMethod (+9 more)

### Community 33 - "customer/api.ts"
Cohesion: 0.16
Nodes (29): articleFor(), assertArticleAvailable(), buildDescr(), buildNewOrderPayload(), calcCouponDiscount(), checkPromo(), countRecentOrdersByPhone(), findSize() (+21 more)

### Community 34 - "banner/api.ts"
Cohesion: 0.12
Nodes (27): adminProductKeys, createBody(), createProduct(), CreateProductInput, defaultRating(), duplicateProduct(), EMPTY_STATS, fetchAdminProducts() (+19 more)

### Community 35 - "addon/api.ts"
Cohesion: 0.14
Nodes (37): addEmailsToRecord(), applyNames(), applyOAuthNames(), applyOAuthProfileBeforeSave(), asObject(), avatarFromVkUser(), avatarFromYandexData(), emailsFromYandexOAuth() (+29 more)

### Community 36 - "order/model.ts"
Cohesion: 0.17
Nodes (15): BadgeInput, badgeKeys, badgeMutations, BadgeRecord, fetchBadges(), mapBadge(), seedFallback(), useCreateBadge() (+7 more)

### Community 37 - "articles.ts"
Cohesion: 0.08
Nodes (24): 1. Singleton-записи, 2. Новая auth-коллекция `app_users` (клиенты витрины), 3. Правки `orders`, 4. Правки `frontpad_settings`, 5. Правки `frontpad_jobs`, 6. Rate limits, TASK_order — профиль клиента, оформление заказа, витрина-модалка, Зона БД / инфры — делает владелец, агент не трогает (+16 more)

### Community 38 - "MobileTabBar.tsx"
Cohesion: 0.16
Nodes (27): bytesToBase64Url(), callbackUrl(), cryptoKey(), exchangeAuthCode(), findExternalUser(), findOrCreateUser(), formEncode(), fromBase64Url() (+19 more)

### Community 39 - "HomePage.tsx"
Cohesion: 0.11
Nodes (17): App(), AdminGate(), AdminLogin, AdminPage, AppRoutes(), AuthCallbackPage, EASE, EXIT_ABS (+9 more)

### Community 40 - "MobileHome.tsx"
Cohesion: 0.13
Nodes (21): invalidateProductRatings(), useAdminReviews(), useCreateReview(), useDeleteReview(), useToggleReviewPublished(), useUpdateReview(), ReviewForm(), ReviewsSection() (+13 more)

### Community 41 - "TagFilters.tsx"
Cohesion: 0.09
Nodes (34): useAccount(), addonKeys, checkPromo(), AppliedCoupon, calcCouponDiscount(), Coupon, CouponKind, formatCouponValue() (+26 more)

### Community 42 - "webhook.js"
Cohesion: 0.27
Nodes (14): applyStatusChange(), constantTimeEqual(), fieldOf(), fillFromObject(), findOrderByFrontpadId(), handleStatusWebhook(), hasHookFields(), jsonResult() (+6 more)

### Community 43 - "pb.ts"
Cohesion: 0.09
Nodes (36): applyQuality(), GraphicsContext, GraphicsContextValue, GraphicsProvider(), GraphicsQuality, readInitialQuality(), useGraphics(), readInitialTheme() (+28 more)

### Community 44 - "package.json"
Cohesion: 0.29
Nodes (7): scripts, build, copy:vk-sdk, dev, gen:pwa-icons, preview, typecheck

### Community 45 - "AdminSidebar.tsx"
Cohesion: 0.18
Nodes (25): applyLedgerDelta(), applyLedgerDeltaTx(), calcOrderEarnAmount(), creditOrderEarn(), creditRegistrationBonus(), debitOrderSpend(), ensureReferralCode(), findLedgerByCustomerReason() (+17 more)

### Community 46 - "CustomerDrawer.tsx"
Cohesion: 0.13
Nodes (16): useDeleteProduct(), useUpdateProduct(), imagesDarkFromProduct(), imagesFromProduct(), matchedTemplateId(), MEAT_OPTIONS, newId(), PreviewToggle() (+8 more)

### Community 47 - "order/model.ts"
Cohesion: 0.15
Nodes (17): bannerFormData(), bannerKeys, bannerMutations, BannerNote, BannerRecord, CreateBannerInput, fetchBannerById(), fetchBanners() (+9 more)

### Community 48 - "@radix-ui/react-slot"
Cohesion: 0.17
Nodes (17): fetchActiveResendJobs(), mapJob(), resendOrder(), useOrderJobs(), useResendOrder(), isFrontpadWarning(), ORDER_STATUS_FLOW, ORDER_STATUS_SOURCE_LABEL (+9 more)

### Community 49 - "HomePage.tsx"
Cohesion: 0.07
Nodes (28): 1.1. Включить API, 1.2. Артикулы товаров, 1.3. Разрешить менять цену в заказе извне (обязательно для совпадения сумм), 1.4. Справочники кодов (выпишите цифры на бумажку), 1.5. Бонусы самой кассы (Frontpad), 2.1. Главные тумблеры, 2.2. URL вебхука, 2.3. Коды оплаты и точка (+20 more)

### Community 50 - "router.tsx"
Cohesion: 0.11
Nodes (22): useDeleteBanner(), AdminLogin(), AdminPage(), GuardedSection(), loadDomMax(), ProductEditorRoute(), SectionStub(), ADMIN_NAV (+14 more)

### Community 51 - "ProductCard.tsx"
Cohesion: 0.24
Nodes (10): categoryKeys, categoryMutations, CategoryRecord, CreateCategoryInput, fetchCategories(), fetchCategoryById(), mapCategory(), UpdateCategoryInput (+2 more)

### Community 52 - "@radix-ui/react-slot"
Cohesion: 0.22
Nodes (15): DEFAULT_CRITERIA, CriteriaScores, fetchRatedProductIds(), ratingKeys, ratingSubmitError(), submitProductRating(), SubmitRatingInput, useOrderRatedProducts() (+7 more)

### Community 53 - "sonner"
Cohesion: 0.17
Nodes (15): useDeleteAddon(), useCoupons(), useDeleteCoupon(), useUpdateCoupon(), useCustomersPage(), BonusSpendBlock(), AddonsSection(), CouponsSection() (+7 more)

### Community 54 - "@tanstack/react-query"
Cohesion: 0.14
Nodes (18): e(), e1(), e5(), e6(), eB(), eU(), n(), ns() (+10 more)

### Community 55 - "Sparkline.tsx"
Cohesion: 0.18
Nodes (17): buildHookUrl(), coerceJsonArray(), coerceJsonObject(), copyDefaultStatusMap(), decodeByteJson(), getHookToken(), isArrayLike(), loadFrontpadSettings() (+9 more)

### Community 56 - "CouponForm.tsx"
Cohesion: 0.15
Nodes (21): completeVkOneTap(), createVkOneTapSession(), resolveVkAppId(), attachVkOneTap(), detachVkOneTap(), isBenignVkError(), mountWidget(), remountWidget() (+13 more)

### Community 57 - "SettingsSection.tsx"
Cohesion: 0.14
Nodes (21): adjustBonus(), bonusKeys, BonusSettingsRecord, bulkSetBonusPercent(), fetchBonusSettings(), fetchCustomerLedger(), LedgerRecord, mapLedger() (+13 more)

### Community 58 - "invalidateProductRatings"
Cohesion: 0.27
Nodes (7): ResolvedLine, BonusEarnHint(), BonusEarnHintProps, CartLineRowProps, CartLineTitle(), CartLineTitleProps, CoinIcon()

### Community 59 - "send.js"
Cohesion: 0.40
Nodes (9): claimOrderSend(), createDryRunJob(), nowPb(), patchFrontpadSettings(), patchOrder(), patchSendFailure(), recordToOrder(), sendOrder() (+1 more)

### Community 60 - "banner-image-field.tsx"
Cohesion: 0.29
Nodes (13): useMyOrders(), canUseStorage(), getLatestLocalOrderId(), isStoredOrder(), listLocalOrderIds(), load(), prune(), rememberLocalOrder() (+5 more)

### Community 61 - "jobs.js"
Cohesion: 0.24
Nodes (16): backoffMinutes(), buildKindFilter(), claimNextJob(), completeJob(), failJob(), formatPbDateTime(), isJobReady(), parseUpdatedMs() (+8 more)

### Community 62 - "http.js"
Cohesion: 0.36
Nodes (4): call(), extractWarnings(), formEncode(), maskSecret()

### Community 63 - "AddonForm.tsx"
Cohesion: 0.05
Nodes (49): formatAddressLine(), AddressSection(), AddressSectionProps, CheckoutDialogProps, PAYMENT_OPTIONS, CheckoutModeToggle(), CheckoutModeToggleProps, OPTIONS (+41 more)

### Community 64 - "loginWithOAuth"
Cohesion: 0.14
Nodes (21): cellNutrition(), defaultNutritionFromSizes(), setCellNutrition(), criterionScore(), criterionStars(), MeatIcon, normalizeDistribution(), ProductNutrition (+13 more)

### Community 65 - "MobileHome.tsx"
Cohesion: 0.12
Nodes (21): Props, DEFAULT_NUTRITION, Props, Button(), ButtonProps, buttonVariants, ALLOWED, formatMb() (+13 more)

### Community 66 - "useCatalogScrollSpy.ts"
Cohesion: 0.20
Nodes (10): couponKeys, couponMutations, CouponRecord, CreateCouponInput, fetchCoupons(), mapCoupon(), PromoCheckFail, PromoCheckOk (+2 more)

### Community 67 - "DesktopHome.tsx"
Cohesion: 0.12
Nodes (15): CartPanelState, useCartPanelStore, CartDock(), HomeMobileTabBar(), catalogSectionId(), Options, useCatalogScrollSpy(), useVitrineScroll() (+7 more)

### Community 68 - "StickyBar.tsx"
Cohesion: 0.17
Nodes (12): ng(), np(), o(), o2(), o3(), og(), ol(), os() (+4 more)

### Community 69 - "sync.js"
Cohesion: 0.32
Nodes (13): formatPbDateTime(), isNoStopsResponse(), isProductsSyncAllowed(), listAllStock(), normalizeArticle(), parsePrice(), parseSaleFlag(), parseSyncDate() (+5 more)

### Community 70 - "CartLineRow.tsx"
Cohesion: 0.13
Nodes (23): useExtras(), useSauces(), useProductBySlug(), PRODUCT_ASPECT_RATIO, compositionOf(), fetchStoppedArticles(), isAddonStopped(), isSizeStopped() (+15 more)

### Community 73 - "category/api.ts"
Cohesion: 0.09
Nodes (22): fetchBonus(), submitReferral(), useProfileBonus(), BonusHistoryReason(), BonusHistoryRow, BONUS_REASON_LABEL, isActiveOrderStatus(), AddressCard() (+14 more)

### Community 74 - "account.tsx"
Cohesion: 0.70
Nodes (4): actorFromAuth(), hookCollectionWrite(), readRequestMeta(), write()

### Community 75 - "files.ts"
Cohesion: 0.18
Nodes (23): COLUMNS, KIND_FILTERS, STATUS_FILTERS, STATUS_FILTERS, ProductOption, ReviewFormProps, STATUS_FILTERS, Column (+15 more)

### Community 76 - "getAccount"
Cohesion: 0.23
Nodes (9): Props, TabId, TABS, PhoneOnboardingProps, CATEGORY_ICONS, CategoryIconPath, Field(), Input() (+1 more)

### Community 77 - "NutritionHint.tsx"
Cohesion: 0.23
Nodes (10): activityLogKeys, ActivityLogsPage, ActivityRecord, fetchActivityLogsPage(), mapLog(), useActivityLogsPage(), ActivityActorType, ActivityLog (+2 more)

### Community 78 - "router.tsx"
Cohesion: 0.22
Nodes (9): i(), nu(), o1(), oB(), oc(), od(), oi(), oz() (+1 more)

### Community 80 - "lucide-react"
Cohesion: 0.44
Nodes (9): applyPrices(), cloneSize(), cloneVariant(), listAll(), loadStockMap(), planProduct(), roundPrice(), sizeLabel() (+1 more)

### Community 81 - "localOrders.ts"
Cohesion: 0.27
Nodes (14): asId(), asString(), avatarFromYandexMeta(), linkPhone(), loginWithOAuth(), mapAddress(), mapAddresses(), mapAppUser() (+6 more)

### Community 82 - "a"
Cohesion: 0.25
Nodes (8): a(), r(), tf(), tg(), to(), tr(), tW(), tz()

### Community 83 - "CategoryForm.tsx"
Cohesion: 0.28
Nodes (8): isProductModalOpen(), LENIS_OPTIONS, Props, ScrollOptions, VitrineScrollApi, VitrineScrollContext, VitrineScrollProvider(), VitrineScrollTarget

### Community 84 - "mapFrontpadSettings"
Cohesion: 0.11
Nodes (15): ALL_CATEGORY, Category, CategoryId, KNOWN_CATEGORY_IDS, KnownCategoryId, ProductBadge, categories, MEAT_VARIANTS (+7 more)

### Community 86 - "cn.ts"
Cohesion: 0.32
Nodes (4): VkOneTap(), VkOneTapProps, AuthButtons(), AuthButtonsProps

### Community 87 - "settings/model.ts"
Cohesion: 0.18
Nodes (17): AccountAuth, AccountContext, AccountProvider(), isAbortError(), refreshAuth(), useAccount(), acceptAuthToken(), accountCacheKey() (+9 more)

### Community 88 - "copy-vkid-sdk.mjs"
Cohesion: 0.33
Nodes (4): dest, destDir, root, src

### Community 91 - "CartLineRow.tsx"
Cohesion: 0.28
Nodes (8): CollectionMutationsConfig, FIELD_CODE_RU, invalidate(), listKeys(), MutationKeys, QueryKey, syncDetail(), wrapError()

### Community 92 - "lib/format.ts"
Cohesion: 0.33
Nodes (7): orderKeys, subscribeOrderStatus(), usePublicOrder(), repeatOrderIntoCart(), useLiveOrder(), OrderTrackPage(), RepeatButton()

### Community 93 - "VitrineScroll.tsx"
Cohesion: 0.21
Nodes (8): CartToggle(), formatOrderSum(), Props, ThemeToggle(), Props, TONE, MobileHeader(), Props

### Community 94 - "crud.ts"
Cohesion: 0.22
Nodes (18): useBadges(), badgeLabel(), minPrice(), needsChooser(), nutritionForPortion(), nutritionOf(), parseWeightGrams(), scaleNutrition() (+10 more)

### Community 95 - "NutritionHint.tsx"
Cohesion: 0.21
Nodes (10): adminCountKeys, AdminCounts, fetchAdminCounts(), useAdminCounts(), filenamesOf(), FileRecord, imageFilenames(), imageUrls() (+2 more)

### Community 96 - "gen-pwa-icons.mjs"
Cohesion: 0.40
Nodes (4): outDir, root, sizes, srcPath

### Community 97 - "react"
Cohesion: 0.16
Nodes (23): articleFor(), ApplyPricesJobResult, asRowList(), buildCells(), CashPriceCell, CashPricePlan, CashPriceStatus, cellDelta() (+15 more)

### Community 98 - "@radix-ui/react-slot"
Cohesion: 0.27
Nodes (7): useCreateCoupon(), CouponForm(), KIND_OPTIONS, Props, toDateInput(), Segmented(), SegmentedProps

### Community 99 - "banner-image-field.tsx"
Cohesion: 0.40
Nodes (4): name, private, type, version

### Community 100 - "inspect-vk-sdk.mjs"
Cohesion: 0.50
Nodes (3): idx, renderIdx, s

### Community 102 - "RegistrationBonusModal.tsx"
Cohesion: 0.15
Nodes (23): claimPwaInstallBonus(), fetchPublicBonusSettings(), usePublicBonusSettings(), publicBonusSettingsFallback(), CheckoutLineRow(), detectInstallPlatform(), dismissPwaForever(), isPwaDismissedForever() (+15 more)

### Community 105 - "addons.ts"
Cohesion: 0.19
Nodes (9): Addon, AddonKind, addons, extras, IMG, sauces, AddonRow(), formatWeight() (+1 more)

### Community 107 - "vk-sdk-cdn.ts"
Cohesion: 0.35
Nodes (11): asString(), clampStar(), emptyDist(), listOrderRatings(), orderHasProduct(), readBody(), recalculateProductRating(), requireAppUser() (+3 more)

### Community 108 - "formatPrice"
Cohesion: 0.12
Nodes (18): DeliveryMode, FrontpadJob, FrontpadJobKind, FrontpadJobStatus, Order, ORDER_STATUS_LABEL, OrderAddressParts, OrderLineAddon (+10 more)

### Community 109 - "localOrders.ts"
Cohesion: 0.13
Nodes (24): useCategories(), useProducts(), useFrontpadStockRealtime(), CheckoutDialogState, useCheckoutDialogStore, SearchDialog(), SearchDialogProps, HomePage() (+16 more)

### Community 112 - "ProductsSection"
Cohesion: 0.16
Nodes (18): useDeleteCategory(), useUpdateCategory(), useAdminProducts(), useToggleProductActive(), hasMissingArticle(), CategoriesSection(), CategoryForm(), applyFilteredReorder() (+10 more)

## Ambiguous Edges - Review These
- `figma-make-app` → `Logo CMYK`  [AMBIGUOUS]
  temp/логотип/лого CMYK.pdf · relation: conceptually_related_to
- `figma-make-app` → `Logo RGB`  [AMBIGUOUS]
  temp/логотип/лого RGB.pdf · relation: conceptually_related_to

## Knowledge Gaps
- **511 isolated node(s):** `name`, `private`, `version`, `type`, `dev` (+506 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **10 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **What is the exact relationship between `figma-make-app` and `Logo CMYK`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **What is the exact relationship between `figma-make-app` and `Logo RGB`?**
  _Edge tagged AMBIGUOUS (relation: conceptually_related_to) - confidence is low._
- **Why does `cn()` connect `AddonForm.tsx` to `addon/api.ts`, `Sushi Catalog UI`, `Meal Add-ons UI`, `FloatingActions.tsx`, `ProductEditor.tsx`, `cn.ts`, `order/api.ts`, `order/model.ts`, `TagFilters.tsx`, `pb.ts`, `CustomerDrawer.tsx`, `router.tsx`, `invalidateProductRatings`, `loginWithOAuth`, `MobileHome.tsx`, `CartLineRow.tsx`, `category/api.ts`, `files.ts`, `getAccount`, `VitrineScroll.tsx`, `crud.ts`, `react`, `@radix-ui/react-slot`, `RegistrationBonusModal.tsx`, `formatPrice`, `localOrders.ts`, `ProductsSection`?**
  _High betweenness centrality (0.092) - this node is a cross-community bridge._
- **Why does `dependencies` connect `package.json` to `banner-image-field.tsx`, `@radix-ui/react-tooltip`, `react-dom`, `react-easy-crop`, `react`, `react-router-dom`, `sonner`, `tailwind-merge`, `category/api.ts`?**
  _High betweenness centrality (0.079) - this node is a cross-community bridge._
- **Why does `VitrineScrollProvider()` connect `CategoryForm.tsx` to `package.json`, `localOrders.ts`?**
  _High betweenness centrality (0.077) - this node is a cross-community bridge._
- **Are the 2 inferred relationships involving `ProductEditor()` (e.g. with `e()` and `n()`) actually correct?**
  _`ProductEditor()` has 2 INFERRED edges - model-reasoned connections that need verification._
- **What connects `name`, `private`, `version` to the rest of the system?**
  _511 weakly-connected nodes found - possible documentation gaps or missing edges._
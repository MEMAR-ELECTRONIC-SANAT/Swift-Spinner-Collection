<p align="center">
  <img src="Images/GitHub-Assets/MES-Divider.svg" alt="MES Divider">
</p>

<div dir="rtl" align="right">

# مجموعه انیمیشن‌های بارگذاری SwiftUI
### Swift Spinner Collection

<p align="center"><img src="Images/GitHub-Assets/MES-Hero-Banner.svg" width="100%" alt="MEMAR ELECTRONIC SANAT — MES"></p>

مجموعه‌ای شامل **۲۸ انیمیشن بارگذاری (Loading Spinner)** پیاده‌سازی‌شده با SwiftUI؛ از نشانگرهای کلاسیک مانند قوس‌های چرخان، نقاط جهنده و نوارهای موجی تا انیمیشن‌های تصویری خلاقانه‌ای مانند تخم‌مرغ در حال سرخ‌شدن، بستنی در حال ذوب‌شدن و بوته‌ی بیابانی در حال حرکت.

این مخزن علاوه بر ارائه یک **Swift Package** برای استفاده در اپلیکیشن‌های دیگر، یک اپلیکیشن نمونه نیز دارد که امکان مشاهده، انتخاب و شخصی‌سازی تمام انیمیشن‌ها را فراهم می‌کند.

> این مخزن در مجموعه پروژه‌های معمار الکترونیک صنعت (MES) برای گردآوری و ارائه این کتابخانه در دسترس توسعه‌دهندگان قرار گرفته است. منبع اصلی پروژه در بخش «منبع و انتساب» معرفی شده است.

<p align="center"><img src="Images/GitHub-Assets/MES-Project-Card.svg" width="100%" alt="معرفی مجموعه ۲۸ انیمیشن SwiftUI"></p>

</div>

<p align="center">
  <img src="docs/navigation.gif" width="280" alt="مرور گالری انیمیشن‌ها و مشاهده جزئیات">
</p>

<div dir="rtl" align="right">

## ویژگی‌ها

<p align="center"><img src="Images/GitHub-Assets/MES-Section-Header.svg" width="100%" alt="ویژگی‌های مجموعه انیمیشن‌های SwiftUI"></p>

- **۲۸ انیمیشن آماده:** شامل ۲۰ نشانگر کلاسیک و ۸ انیمیشن تصویری.
- **قابل استفاده به‌صورت Swift Package:** نصب آسان از طریق Swift Package Manager و واردکردن ماژول `Spinners`.
- **پیاده‌سازی خالص با SwiftUI:** ترسیم انیمیشن‌ها با `Canvas` و به‌روزرسانی فریم‌ها با `TimelineView`؛ بدون نیاز به فایل تصویری، Lottie یا کتابخانه جانبی.
- **اندازه‌پذیر:** قابل استفاده از نشانگر کوچک ۲۰pt تا نمایش در ابعاد بزرگ.
- **شخصی‌سازی رنگ و حرکت:** انتخاب رنگ، گرادیان دو‌رنگ، تغییر پیوسته رنگ و تنظیم سرعت از ۰٫۲۵ تا ۴ برابر.
- **دسترس‌پذیری:** توقف انیمیشن در صورت فعال بودن Reduce Motion و معرفی نشانگر با عنوان Loading برای VoiceOver.
- **چندسکویی:** پشتیبانی از iOS، iPadOS، macOS و visionOS مطابق نسخه‌های اعلام‌شده در نیازمندی‌ها.

## پیش‌نمایش محیط و انیمیشن‌ها

</div>

<p align="center">
  <img src="docs/gallery.png" width="200" alt="گالری همه انیمیشن‌ها">
  &nbsp;
  <img src="docs/detail-chemical-reaction.png" width="200" alt="ChemicalReaction با گرادیان">
  &nbsp;
  <img src="docs/detail-melting-ice-cream.png" width="200" alt="MeltingIceCream با گرادیان">
  &nbsp;
  <img src="docs/detail-dna-helix.png" width="200" alt="DnaHelix با گرادیان">
</p>

<div dir="rtl" align="right">

## نمونه انیمیشن‌ها

در تصاویر متحرک زیر، چند نمونه از انیمیشن‌های مجموعه نمایش داده شده‌اند:

</div>

| انیمیشن | پیش‌نمایش | انیمیشن | پیش‌نمایش |
|:---:|:---:|:---:|:---:|
| `MeltingIceCream` | ![MeltingIceCream](docs/melting-ice-cream.gif) | `Tumbleweed` | ![Tumbleweed](docs/tumbleweed.gif) |
| `ChemicalReaction` | ![ChemicalReaction](docs/chemical-reaction.gif) | `NewtonCradle` | ![NewtonCradle](docs/newton-cradle.gif) |
| `PancakeBatter` | ![PancakeBatter](docs/pancake-batter.gif) | `DnaHelix` | ![DnaHelix](docs/dna-helix.gif) |

<p align="center">
  <img src="docs/controls.gif" width="260" alt="تنظیم رنگ، گرادیان، چرخه رنگ و سرعت انیمیشن">
</p>

<div dir="rtl" align="right">

## فهرست انیمیشن‌ها

### انیمیشن‌های کلاسیک

| نام | توضیح |
|---|---|
| `SpokeSpinner` | مجموعه‌ای از شعاع‌ها با یک بخش روشن که در جهت ساعت‌گرد حرکت می‌کند |
| `ExpressiveArc` | قوس چرخانی که طول آن به‌صورت پیوسته افزایش و کاهش می‌یابد |
| `CometSpinner` | نقطه‌ای روشن با دنباله‌ای محوشونده |
| `DualRing` | دو جفت قوس که در جهت مخالف می‌چرخند |
| `PulseRipple` | هسته‌ای ضربانی با حلقه‌های موجی محوشونده |
| `BouncingDots` | سه نقطه که به‌ترتیب بالا و پایین می‌روند |
| `WaveBars` | میله‌هایی با حرکت موجی شبیه اکولایزر |
| `GridPulse` | شبکه ۳×۳ از خانه‌هایی با تغییر اندازه موجی |
| `FlippingSquare` | مربعی که حول دو محور پشت سر هم می‌چرخد |
| `ChasingBlocks` | دو بلوک که در گوشه‌های یک مربع حرکت می‌کنند |
| `NewtonCradle` | آونگ نیوتنی با گوی‌های انتهایی در حال نوسان |
| `InfinityTrail` | دنباله‌ای باریک‌شونده که روی مسیر بی‌نهایت حرکت می‌کند |
| `DnaHelix` | دو رشته نقطه‌ای با حرکت پیچشی و القای عمق |
| `AtomOrbit` | الکترون‌هایی که در مدارهای مایل به دور هسته می‌چرخند |
| `HeartbeatLine` | ترسیم خط ضربان قلب (ECG) با جلوه درخشان |
| `MorphingPolygon` | تغییر شکل تدریجی از دایره به مثلث و شش‌ضلعی |
| `LiquidFill` | ظرفی گرد که با موج‌های متحرک پر و خالی می‌شود |
| `ClockSpinner` | صفحه ساعت با عقربه‌های چرخان |
| `BouncingBall` | توپ جهنده با شبیه‌سازی گرانش و تغییر شکل هنگام برخورد |
| `StripedBar` | نوار پیشرفت نامعین با خطوط مورب متحرک |

### انیمیشن‌های تصویری

| نام | توضیح |
|---|---|
| `ChemicalReaction` | بالن آزمایشگاهی با حباب‌های جهنده و دود |
| `ThunderCloud` | ابر بارانی همراه با قطرات مورب و رعدوبرق |
| `Seedling` | جوانه‌ای که رشد می‌کند، برگ‌هایش را باز می‌کند و تکان می‌خورد |
| `PancakeBatter` | همزنی که در کاسه‌ای از مایه پنکیک حرکت دورانی دارد |
| `MeltingIceCream` | بستنی در حال افتادگی و چکیدن روی مخروط وافل |
| `CookieBites` | بیسکویت شکلاتی که به‌تدریج گاز زده می‌شود |
| `FriedEgg` | تخم‌مرغی که در ماهیتابه شکسته شده و جلزولز می‌کند |
| `Tumbleweed` | بوته‌ای بیابانی که روی زمین حرکت و جهش می‌کند |

## روش استفاده از انیمیشن‌ها

برای استفاده از این مجموعه در اپلیکیشن خود، دو روش وجود دارد:

1. افزودن مخزن به پروژه با **Swift Package Manager**؛ روش پیشنهادی برای استفاده و دریافت به‌روزرسانی‌ها.
2. کپی‌کردن فایل‌های Swift موردنیاز به پروژه؛ مناسب زمانی که نمی‌خواهید وابستگی خارجی به پروژه اضافه کنید.

### روش اول: نصب با Swift Package Manager

در Xcode:

1. پروژه خود را باز کنید.
2. از منوی **File → Add Package Dependencies…** استفاده کنید.
3. نشانی مخزن MES را وارد کنید:

</div>

```text
https://github.com/MEMAR-ELECTRONIC-SANAT/Swift-Spinner-Collection.git
```

<div dir="rtl" align="right">

4. شاخه `main` را انتخاب کنید و بسته را به Target اپلیکیشن اضافه کنید.
5. پس از نصب، ماژول `Spinners` را در فایل Swift موردنظر وارد کنید.

</div>

```swift
import SwiftUI
import Spinners

struct ContentView: View {
    var body: some View {
        VStack(spacing: 24) {
            SpokeSpinner()
                .frame(width: 40, height: 40)

            CometSpinner(color: .mint)
                .frame(width: 48, height: 48)

            MeltingIceCream(color: .pink, period: 4)
                .frame(width: 64, height: 64)
        }
    }
}
```

<div dir="rtl" align="right">

در صورت استفاده از `Package.swift` می‌توانید وابستگی را به شکل زیر تعریف کنید:

</div>

```swift
dependencies: [
    .package(
        url: "https://github.com/MEMAR-ELECTRONIC-SANAT/Swift-Spinner-Collection.git",
        branch: "main"
    )
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "Spinners", package: "Swift-Spinner-Collection")
        ]
    )
]
```

<div dir="rtl" align="right">

### روش دوم: افزودن مستقیم فایل‌ها به پروژه

اگر قصد استفاده از Swift Package Manager را ندارید:

1. از پوشه `Sources/Spinners` فایل انیمیشن موردنظر را انتخاب کنید.
2. فایل Swift آن را به پروژه Xcode اضافه کنید.
3. فایل `SpinnerSupport.swift` را نیز به پروژه اضافه کنید؛ این فایل شامل ابزارهای مشترک مانند ساعت انیمیشن، پالت رنگ و توابع ریاضی است.
4. اگر از گرادیان استفاده می‌کنید، فایل `GradientSpinner.swift` را هم اضافه کنید.
5. مطمئن شوید فایل‌ها به Target اپلیکیشن اضافه شده‌اند.

**نکته:** فایل‌های انیمیشن به یکدیگر وابستگی‌های احتمالی دارند؛ بنابراین برای روش کپی مستقیم، در صورت مشاهده خطای کامپایل، وابستگی‌های فایل انتخاب‌شده را نیز بررسی کنید.

### تنظیم اندازه و رنگ

اندازه هر انیمیشن را با modifier استاندارد `.frame()` مشخص کنید:

</div>

```swift
// اندازه 32 در 32 نقطه
BouncingDots(color: .cyan)
    .frame(width: 32, height: 32)

// اندازه بزرگ‌تر با رنگ دلخواه
NewtonCradle(color: .orange)
    .frame(width: 100, height: 80)
```

<div dir="rtl" align="right">

### استفاده از گرادیان رنگی

برای نمایش انیمیشن با دو یا چند رنگ، از `GradientSpinner` استفاده کنید. این کامپوننت، انیمیشن اصلی را به‌عنوان ماسک به کار می‌گیرد و گرادیان را روی آن نمایش می‌دهد:

</div>

```swift
GradientSpinner(colors: [.pink, .orange]) { color in
    CometSpinner(color: color)
}
.frame(width: 48, height: 48)
```

<div dir="rtl" align="right">

### تغییر سرعت انیمیشن‌ها

با استفاده از `spinnerTimeScale` می‌توانید سرعت تمام انیمیشن‌های داخل یک View را به‌صورت مشترک تغییر دهید:

</div>

```swift
VStack(spacing: 20) {
    SpokeSpinner()
        .frame(width: 40, height: 40)

    WaveBars()
        .frame(width: 60, height: 40)
}
.environment(
    \.spinnerTimeScale,
    SpinnerTimeScale(speed: 2)
)
```

<div dir="rtl" align="right">

در مثال بالا سرعت انیمیشن‌ها دو برابر حالت عادی است. مقادیر متداول:

- `speed: 0.5` سرعت نصف حالت عادی
- `speed: 1.0` سرعت عادی
- `speed: 2.0` سرعت دو برابر

تغییر سرعت با استفاده از `SpinnerTimeScale` به‌گونه‌ای انجام می‌شود که انیمیشن از موقعیت زمانی فعلی ادامه پیدا کند و هنگام تغییر سرعت پرش ناگهانی نداشته باشد.

## اجرای اپلیکیشن نمونه

در پوشه `Example/` یک پروژه نمونه Xcode قرار دارد که گالری تمام ۲۸ انیمیشن را نمایش می‌دهد.

برای اجرا:

1. فایل `Example/SpinnerCollection.xcodeproj` را در Xcode باز کنید.
2. یک مقصد اجرا (Simulator یا دستگاه سازگار) انتخاب کنید.
3. دکمه Run را بزنید.
4. در گالری، انیمیشن موردنظر را انتخاب کنید تا صفحه جزئیات آن باز شود.

در صفحه جزئیات امکان انجام موارد زیر وجود دارد:

- تغییر رنگ انیمیشن با اسلایدر رنگ
- فعال‌کردن گرادیان و انتخاب رنگ دوم
- فعال‌کردن چرخه تدریجی رنگ‌ها
- کاهش یا افزایش سرعت انیمیشن از ۰٫۲۵ تا ۴ برابر
- مشاهده انیمیشن در اندازه‌های متداول رابط کاربری، از ۲۰ تا ۶۴ نقطه

## ساختار مخزن

</div>

```text
Swift-Spinner-Collection/
├── Package.swift
├── Sources/
│   └── Spinners/
│       ├── SpinnerSupport.swift
│       ├── GradientSpinner.swift
│       └── ... 28 spinner implementations
├── Example/
│   └── SpinnerCollection.xcodeproj/
├── docs/
│   ├── gallery.png
│   ├── navigation.gif
│   ├── controls.gif
│   └── ... screenshots and animation previews
├── LICENSE
└── README.md
```

<div dir="rtl" align="right">

## نیازمندی‌ها

<p align="center"><img src="Images/GitHub-Assets/MES-Status-Strip.svg" width="100%" alt="نیازمندی‌ها و منابع توسعه Swift Spinner Collection"></p>

| بخش | نیازمندی |
|---|---|
| Swift Package | iOS 18، macOS 15، visionOS 2 و Swift 6.2 |
| اپلیکیشن نمونه | Xcode 26؛ نسخه‌های هدف اعلام‌شده در پروژه شامل iOS/iPadOS 26.2، macOS 15.7 و visionOS 26.2 است |

هر فایل انیمیشن دارای پیش‌نمایش مستقل Xcode با `#Preview` است؛ بنابراین می‌توانید بدون اجرای اپلیکیشن نمونه، پیش‌نمایش هر کامپوننت را در محیط Xcode مشاهده کنید.

## منبع و انتساب

این مخزن بر پایه پروژه اصلی زیر تهیه و ارائه شده است:

**مخزن اصلی:** [karmicDev/Swift-Spinner-Collection](https://github.com/karmicDev/Swift-Spinner-Collection)

**نویسنده پروژه اصلی:** [Michael Karbe (@karmicDev)](https://github.com/karmicDev)

کد منبع پروژه اصلی تحت مجوز **MIT** منتشر شده است. هنگام استفاده، بازنشر یا ایجاد نسخه مشتق‌شده، متن مجوز و اعلان حق نشر موجود در فایل `LICENSE` باید حفظ شود.

مخزن MES با هدف گردآوری و ارائه دسترس‌پذیرتر این مجموعه در فضای GitHub نگهداری می‌شود. برای اطلاع از تغییرات و نسخه‌های این مخزن، به صفحه اصلی پروژه مراجعه کنید.

## تصاویر و دیاگرام‌های راهنما

تصاویر گالری و فایل‌های GIF موجود در پوشه `docs/` برای نمایش ظاهر و رفتار انیمیشن‌ها در همین مستند استفاده شده‌اند.

</div>

<div dir="rtl" align="right">

## تهیه و تدوین

**معمار الکترونیک صنعت (MES)**  
همراه شما در مسیر طراحی و ساخت مدارهای مطمئن

- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)
- Telegram: [@Memar_Electronic](https://t.me/Memar_Electronic)
- Instagram: [Memar.Electronic](https://www.instagram.com/Memar.Electronic)

</div>

---

---

<div align="left">

# Swift Spinner Collection

A collection of **28 handcrafted SwiftUI loading animations**, ranging from classic indicators such as spinning arcs, bouncing dots and wave bars to illustrated animations such as a frying egg, melting ice cream and a tumbleweed.

This repository provides both a reusable **Swift Package** and a demo application for browsing and customizing the complete collection.

</div>

<p align="center">
  <img src="docs/navigation.gif" width="280" alt="Browsing the spinner gallery and opening detail screens">
</p>

## Features

- **28 spinners:** 20 classic loading indicators and 8 illustrated animations.
- **Swift Package:** install through Swift Package Manager and import `Spinners`.
- **Pure SwiftUI:** rendered with `Canvas` and `TimelineView`; no image assets, Lottie files or third-party runtime dependencies.
- **Scalable:** suitable for compact 20 pt indicators as well as larger layouts.
- **Live customization:** color selection, two-color gradients, continuous hue cycling and speed control from 0.25× to 4×.
- **Accessibility:** animations pause when Reduce Motion is enabled; VoiceOver announces each spinner as “Loading”.
- **Multiplatform:** iOS, iPadOS, macOS and visionOS, subject to the platform requirements below.

## Screenshots

<p align="center">
  <img src="docs/gallery.png" width="200" alt="Gallery of all spinners">
  &nbsp;
  <img src="docs/detail-chemical-reaction.png" width="200" alt="ChemicalReaction with a gradient">
  &nbsp;
  <img src="docs/detail-melting-ice-cream.png" width="200" alt="MeltingIceCream with a gradient">
  &nbsp;
  <img src="docs/detail-dna-helix.png" width="200" alt="DnaHelix with a gradient">
</p>

## Animated previews

| Spinner | Preview | Spinner | Preview |
|:---:|:---:|:---:|:---:|
| `MeltingIceCream` | ![MeltingIceCream](docs/melting-ice-cream.gif) | `Tumbleweed` | ![Tumbleweed](docs/tumbleweed.gif) |
| `ChemicalReaction` | ![ChemicalReaction](docs/chemical-reaction.gif) | `NewtonCradle` | ![NewtonCradle](docs/newton-cradle.gif) |
| `PancakeBatter` | ![PancakeBatter](docs/pancake-batter.gif) | `DnaHelix` | ![DnaHelix](docs/dna-helix.gif) |

<p align="center">
  <img src="docs/controls.gif" width="260" alt="Changing color, gradient, color cycling and speed">
</p>

## Spinner list

### Classic

| Spinner | Description |
|---|---|
| `SpokeSpinner` | Ring of spokes with a bright head stepping clockwise |
| `ExpressiveArc` | Material-style arc that grows and shrinks while spinning |
| `CometSpinner` | Bright head with a long fading tail |
| `DualRing` | Two pairs of arcs spinning in opposite directions |
| `PulseRipple` | Pulsing core sending out fading rings |
| `BouncingDots` | Three dots hopping one after another |
| `WaveBars` | Equalizer bars rippling in a wave |
| `GridPulse` | 3×3 tiles shrinking and growing in a diagonal wave |
| `FlippingSquare` | Square flipping over one axis, then the other |
| `ChasingBlocks` | Two blocks tumbling around the corners of a square |
| `NewtonCradle` | Newton's cradle with swinging end balls |
| `InfinityTrail` | Tapered comet racing around a figure-eight |
| `DnaHelix` | Two dotted strands twisting with depth |
| `AtomOrbit` | Electrons circling a nucleus on tilted orbits |
| `HeartbeatLine` | Glowing pulse drawing an ECG trace |
| `MorphingPolygon` | Shape morphing from circle to triangle to hexagon |
| `LiquidFill` | Round flask filling and draining with rolling waves |
| `ClockSpinner` | Clock face with spinning hands |
| `BouncingBall` | Ball bouncing under gravity and squashing on impact |
| `StripedBar` | Indeterminate barber-pole progress bar |

### Illustrated

| Spinner | Description |
|---|---|
| `ChemicalReaction` | Bubbling flask with popping bubbles and smoke |
| `ThunderCloud` | Rain cloud with slanted rain and lightning |
| `Seedling` | Seed sprouting, unfolding its leaves and swaying |
| `PancakeBatter` | Whisk circling through a bowl of swirling batter |
| `MeltingIceCream` | Scoop sagging and dripping down a waffle cone |
| `CookieBites` | Chocolate chip cookie eaten bite by bite |
| `FriedEgg` | Egg cracking into a pan and sizzling |
| `Tumbleweed` | Tumbleweed bouncing across the desert |

## Installation and usage

### Add the package in Xcode

1. Open your project in Xcode.
2. Select **File → Add Package Dependencies…**.
3. Enter the MES repository URL:

```text
https://github.com/MEMAR-ELECTRONIC-SANAT/Swift-Spinner-Collection.git
```

4. Select the `main` branch and add the package to your app target.
5. Import the `Spinners` module in the Swift file where you want to use a spinner.

### Basic usage

```swift
import SwiftUI
import Spinners

struct ContentView: View {
    var body: some View {
        VStack(spacing: 24) {
            SpokeSpinner()
                .frame(width: 40, height: 40)

            CometSpinner(color: .mint)
                .frame(width: 48, height: 48)

            MeltingIceCream(color: .pink, period: 4)
                .frame(width: 64, height: 64)
        }
    }
}
```

### Package.swift

```swift
dependencies: [
    .package(
        url: "https://github.com/MEMAR-ELECTRONIC-SANAT/Swift-Spinner-Collection.git",
        branch: "main"
    )
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "Spinners", package: "Swift-Spinner-Collection")
        ]
    )
]
```

### Use a gradient

`GradientSpinner` can apply a multi-color gradient to any spinner:

```swift
GradientSpinner(colors: [.pink, .orange]) { color in
    CometSpinner(color: color)
}
.frame(width: 48, height: 48)
```

### Control animation speed

Use the shared `spinnerTimeScale` environment value to change the speed of spinners in a view hierarchy:

```swift
VStack(spacing: 20) {
    SpokeSpinner()
        .frame(width: 40, height: 40)

    WaveBars()
        .frame(width: 60, height: 40)
}
.environment(
    \.spinnerTimeScale,
    SpinnerTimeScale(speed: 2)
)
```

`speed: 0.5` runs at half speed, `speed: 1.0` is the default, and `speed: 2.0` runs twice as fast. Speed changes are re-anchored to the current animation time to avoid visible jumps.

### Copy source files instead of using SPM

If you do not want to add a package dependency:

1. Copy the required spinner source file(s) from `Sources/Spinners/` into your Xcode project.
2. Also include `SpinnerSupport.swift`, which provides shared timing, palette and math utilities.
3. Include `GradientSpinner.swift` if you use gradient rendering.
4. Ensure the copied files are included in your app target.
5. Check for any additional source-level dependencies when copying individual spinner implementations.

## Demo application

The `Example/` directory contains an Xcode project with a full-screen gallery of all 28 spinners.

To run it, open `Example/SpinnerCollection.xcodeproj` in Xcode and press **Run**. Select a spinner to open its detail screen, where you can:

- Change its hue with a color slider.
- Enable a gradient and choose the second color.
- Cycle colors continuously around the color wheel.
- Adjust animation speed from 0.25× to 4×.
- Preview the spinner at common UI sizes from 20 to 64 pt.

The demo uses the package directly from this repository, so edits under `Sources/Spinners/` appear in the demo after rebuilding.

## How it works

- **Time-driven rendering:** `SpinnerClock` uses `TimelineView(.animation)` to provide the current animation time. Frames are calculated from time rather than accumulated state.
- **Canvas drawing:** each spinner draws its frame in a `Canvas`; illustrated spinners use fixed design coordinates scaled to fit the available view.
- **Gradient masking:** `GradientSpinner` uses a white-rendered spinner as a mask for a linear gradient, preserving the spinner's opacity and fades.
- **Smooth speed scaling:** `SpinnerTimeScale` maps real time to animation time and re-anchors when speed changes.
- **Reduce Motion support:** `SpinnerClock` pauses its animation when the system Reduce Motion accessibility setting is enabled.

## Repository layout

```text
Swift-Spinner-Collection/
├── Package.swift
├── Sources/
│   └── Spinners/
│       ├── SpinnerSupport.swift
│       ├── GradientSpinner.swift
│       └── ... 28 spinner implementations
├── Example/
│   └── SpinnerCollection.xcodeproj/
├── docs/
│   ├── gallery.png
│   ├── navigation.gif
│   ├── controls.gif
│   └── ... screenshots and animation previews
├── LICENSE
└── README.md
```

## Requirements

| Component | Requirements |
|---|---|
| Swift Package | iOS 18, macOS 15, visionOS 2, Swift 6.2 |
| Demo app | Xcode 26; project deployment targets include iOS/iPadOS 26.2, macOS 15.7 and visionOS 26.2 |

Each spinner source file also includes an Xcode `#Preview`.

## Source and attribution

This repository is based on the original project:

**Original source:** [karmicDev/Swift-Spinner-Collection](https://github.com/karmicDev/Swift-Spinner-Collection)  
**Original author:** [Michael Karbe (@karmicDev)](https://github.com/karmicDev)

The original source is distributed under the **MIT License**. Retain the copyright notice and license text in `LICENSE` when using, modifying or redistributing the code.

The MES repository is maintained to organize and make this collection accessible within the MES GitHub organization. Please refer to the original repository and its license for upstream source history and licensing terms.

## Guide images and diagrams

The screenshots and animated GIF previews in `docs/` illustrate the gallery, individual spinner designs and customization controls.

</div>

<p align="center">
  <img src="Images/GitHub-Assets/MES-Thank-You-Footer.svg" alt="MES Thank You">
</p>

<div align="left">

## Prepared by

**MEMAR ELECTRONIC SANAT (MES)**  
*Your partner in the design and development of reliable circuits.*

- GitHub: [MEMAR-ELECTRONIC-SANAT](https://github.com/MEMAR-ELECTRONIC-SANAT)
- Telegram: [@Memar_Electronic](https://t.me/Memar_Electronic)
- Instagram: [Memar.Electronic](https://www.instagram.com/Memar.Electronic)

</div>

<p align="center">
  <img src="Images/GitHub-Assets/MES_Animated_Logo_640x480.svg" width="180" alt="MES Animated Logo">
</p>

# PortegalYTAddon 1.6.1 — رفع کرش + ماژول Void Kill

فایل نصبی: `PortegalYTAddon-1.6.1-MC1.21.11-crashfix-voidkill.jar`
(همان ادآن خودت است، فقط نسخه‌ی ۱.۶.۱ با محافظ کرش و ماژول Void Kill)

## ۱) نصب
1. از پوشه‌ی `mods` فایل قدیمی `PortegalYTAddon-1_6_0-MC1_21_11.jar` را **حذف/جابه‌جا** کن.
2. فایل جدید `PortegalYTAddon-1.6.1-MC1.21.11-crashfix-voidkill.jar` را در همان `mods` بگذار.
3. بازی را با Fabric (MC 1.21.11، Meteor Client) اجرا کن. نیازی به نصب اضافه‌ی چیز دیگری نیست.
4. در Meteor در تب **Combat** ماژول **Void Kill** (`void-kill`) اضافه شده؛ با کلید میانبر یا کلیک روشنش کن.

## ۲) چرا بازی می‌رفت بیرون؟
در این ادآن دو نوع ماژول هست:
- ماژول‌هایی که از مسیر Wurst (`Hack`) می‌آیند: خطای داخلشان گرفته می‌شود.
- ماژول‌هایی که **مستقیم از `Module` خود Meteor** ارث می‌برند و با `@EventHandler` روی ایونت‌باس Meteor کار می‌کنند (تمام ماژول‌های MaceKill / GodKill / KillAura / Flight / Teleport / Aura …).

ایونت‌باس Meteor استثنای داخل handler را **نمی‌گیرد**؛ یعنی اگر داخل یکی از این ماژول‌ها یک NullPointerException یا خطای پکت رخ بدهد، مستقیم می‌رود داخل tick کلاینت و بازی با خطای «Ticking client» بسته می‌شود. چند ماژول هم‌زمان (مثلاً چند MaceKill/GodKill با هم) شانس این خطا را بیشتر می‌کند، چون همه‌شان روی یک پکت ضربه کار می‌کنند و پکت‌ها را cancel/دوباره ارسال می‌کنند.

## ۳) چه چیزی اصلاح شد؟
در ۶۶ کلاس از ادآن، **۱۵۱ متد** (تمام ۸۰ هندلر `@EventHandler` + متدهای `onActivate` / `onDeactivate` / `onTick`) داخل `try/catch (Throwable)` قرار گرفتند:
- اگر هر ماژولی خطا بدهد، فقط همان یک اجرا رد می‌شود و در لاگ `[PortegalYT] guarded handler failed: ...` چاپ می‌شود؛ بازی دیگر بسته نمی‌شود.
- هیچ منطق ماژول‌ها تغییر نکرده؛ فقط محافظ اضافه شده. Mixin جدیدی اضافه نشده و وابستگی جدیدی لازم نیست.

ماژول‌های مشکل‌دار (همه‌ی این‌ها مستقیم روی ایونت‌باس Meteor بودند و حالا محافظ دارند):

- **Mace / Kill:** MaceGodKill، MaceDmgPro، MaceAttect، MaceSmashKill، MaceInstaKill، MaceCombo، MaceKillOrg، MaceKillFast، MaceKillDev، MaceKillNew، MaceKillOld، MaceKillLegacy، MaceKillMod، MaceKillPlus، MaceKillNoKick، MaceBreakerPro، MaceMissLite، MaceOneTap، MaceTpAura، LegitMaceKill، TpMace، InstaKill، GodKill، HellKill، KillAura، KillAuraMeteor
- **Aura / Teleport / Hit:** AutoTp، AutoTpAura، PlayerTpAura، PlayerTpPlus، TeleportAura، FastAttack، Hitback، AutoDodge، InfiniChat/HitParticles/ItemSwitchHack/ItemEspHack/FancyChatHack (مربوط به پکت/چت)
- **Flight / Speed / Move:** Flight، FlightPlus، FastFlight، UFlight، UberFlight، MeteorFlight، SpeedFlightPlus، TimerFlightPlus، FastBreak، FastPlace، GhostMode، Godmode، Jannati، InfiniteReach، ReachPlus، VaultHack، QantomAura
- **Totem / Auto:** AutoTotemPlus، KirkAutoTotem، KirkFakePlayer، ForeignHack، AutoEz، PortegalAI، PortegalYT
- **هسته‌ی مشترک:** Bridge (روتر ایونت‌های Wurst روی ایونت‌باس Meteor) و MaceQueue (صف پکت ضربه) — این دو تا هم اگر خطا بدهند بازی را می‌بستند، حالا محافظ دارند.
- **Unlimited:** نخ اضافه‌ی daemon (اگر خطا بدهد فقط همان نخ می‌میرد و بازی را نمی‌بندد).

## ۴) Void Kill
- نام در Meteor: **Void Kill** (دسته‌ی Combat)، نام داخلی `void-kill`.
- تنظیمات: Target (Players / Mobs / All)، Ignore Friends، Ignore Creative، Mode، Preset قدرت (Maximum / Extreme / Strong / Manual)، Range، Rate، Power، Block Step، Max Targets، Void Depth، … ، Command (اختیاری، فقط اگر OP داری) و Self-TP.
- سه مکانیزم واقعی: ضربه‌ی اسپرینت/ناک‌بک پشت‌سرهم، دستور `/tp` به void (نیاز به OP)، و تلپورت خودمان با پکت‌های موقعیت (PlayerMove) برای رسیدن به هدف.
- **محدودیت صادقانه:** هیچ پکت کلاینتی نمی‌تواند مستقیماً بازیکن/موبایل دیگری را در سرور تلپورت کند؛ این کار فقط با دستور (OP) یا ناک‌بک واقعی ممکن است. شدت واقعی به آنتی‌چیت/پلاگین سرور و محدودیت نرخ پکت وانیلا/Paper بستگی دارد. حداکثر اسلایدرها هم عمداً محدود شده تا مثل `Unlimited` باعث مصرف بیش‌ازحد حافظه نشود.
- کد منبع ماژول در `VoidKillModule.java` و پروژه‌ی جداگانه در `void-kill-addon.zip` هم موجود است.

## ۵) اگر باز هم بیرون رفت
فایل `logs/latest.log` را بفرست؛ دنبال خطای `Ticking client` یا `[PortegalYT] guarded handler failed` بگرد. با این محافظ دیگر نباید استثنای ماژول‌ها بازی را ببندد؛ اگر باز هم بست، علت بیرون از handlerهای ادآن است (مثلاً OOM از Unlimited یا کرش خود Meteor/درایور گرافیک) که از لاگ مشخص می‌شود.

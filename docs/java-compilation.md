# Java Compilation Audit

Static compilation notes for `cu.uci.android.apklis` (`2.0.1`, `versionCode` `202609030`).

## Scope & Dependencies

- The 24 reconstructed classes in `app/src/main/java/cu/uci/android/apklis/` depend directly on R8-repackaged classes in `defpackage.*` as well as AndroidX, Material 3, OkHttp 3, Retrofit 2, and Kotlin stdlib.
- Full `javac` compilation requires generating a local `target-bytecode.jar` from the APK's `classes.dex` via `dex2jar` alongside an Android SDK `android.jar` (`make compile-audit ANDROID_JAR=... BYTECODE_JAR=...`).

## Observed `make compile-audit` Results (2026-11-15)

- **Command**: `ANDROID_JAR=$HOME/Library/Android/sdk/platforms/android-37.0/android.jar make compile-audit`
- **Compiler**: `javac 17.0.15` (`24` clean sources + generated `cu.uci.android.apklis.R`)
- **Classpath**: `android-37.0/android.jar` + `.workspace/tools/target-bytecode.jar`
- **Result**: failed at the parse phase with **48 errors in 3 files** (`illegal start of expression` / `: expected` from JADX `??` unknown-type placeholder declarations across 16 sites):
  - `app/src/main/java/cu/uci/android/apklis/presentation/service/ApkDownloadService.java`: 42 errors (14 `??` sites in `d(...)`, lines 421–567, alongside JADX variable-reuse artifacts).
  - `app/src/main/java/cu/uci/android/apklis/presentation/provider/PaymentProvider.java`: 3 errors (1 `??` site at line 99: `?? BooleanValue = sharedPreferences.getBoolean(...)`).
  - `app/src/main/java/cu/uci/android/apklis/presentation/ui/detail/AppDetailActivity.java`: 3 errors (1 `??` site at line 228: `?? r16 = str;`).
- **After fixing JADX `??` parse artifacts**: Re-running `make compile-audit` passed the parse phase across all 24 clean files and reached type/symbol attribution (`3,165` errors in `24` files), dominated by synthetic `import defpackage.*;` imports that do not exist in `.workspace/tools/target-bytecode.jar` (where R8 root-package classes live in the unnamed/default package rather than `defpackage`).

## Observed `make compile-audit` Results (2026-12-17)

- **Command**: `make compile-audit ANDROID_JAR=$HOME/Library/Android/sdk/platforms/android-36/android.jar` (`javac 17.0.15`, `24` clean sources + generated `R.java`).
- **Before**: `3,165` errors in `24` files. **After**: `2,892` errors in `24` files (`-273`).
- **Classpath**: `scripts/compile-reconstruction.py` now compiles against `android.jar` + a filtered copy of `target-bytecode.jar` without the classes keyed in `mappings/classes.json` (inner classes included; `defpackage.X` keys resolve to the jar's unnamed-package `X.class`). `report.json` records `bytecode_excluded_reconstructed_classes: 27`. Unlike Nauta, this removed no shadowing errors here: the jar's `cu.uci.*` copies carry the same names as the clean sources (which take precedence), so the filter is kept for parity and to guarantee clean sources are the only definition of reconstructed classes.
- **Source fixes** (behavior-preserving, checked against JADX/smali):
  - Replaced references to the obfuscated names of reconstructed collaborators (`wh`, `j42`, `rt3`, `uo1`) with `ApklisApiService`, `AccountManagerHelper`, `UserPreferences`, `LicenseResponse` in 6 files (`-32`).
  - `AppDetailActivity` and `MainActivity` have bytecode fields named `R` (`ImageView`, `CircleImageView`) that obscure the `R` class (JLS 6.4.2); resource references are now fully qualified as `cu.uci.android.apklis.R.*` (`-230`).
  - `ApklisLicenseProvider.query`: JADX dropped the `NameNotFoundException e` local (collides with field `e`); declared it in both catch blocks.
  - `AppDetailActivity` rating dialog: the star click listener captured the mutating loop index `i3`; it now captures a per-iteration `final` copy, matching smali `wl.f:I`.
  - `MainActivity.u`/`x` (JADX "multi-variable type inference failed"): removed no-op reassignments of `final` captures to the identical unmodified parameter (`v11Var4 = v11Var2`, `f2 = f`) and converted dex int-as-boolean stores (`z2 = i2` → `i2 != 0`, `z2 = 0` → `false`).
- **Remaining 2,892 errors — all attributable to the unnamed package** (fact: every one of the `226` missing class symbols is a top-level class in the jar's unnamed package, which holds `4,796` top-level classes including R8-repackaged AndroidX/Kotlin/OkHttp/Retrofit/Gson code):
  - `432` `package defpackage does not exist` (`274` distinct `import defpackage.*;` lines) and `2,360` `cannot find symbol` (`1,283` class, `811` variable — mostly unresolved class qualifiers such as `rf1.W(...)` — and `266` method, mostly members inherited from unresolved supertypes).
  - `6` `package un/f70 does not exist`: fully qualified static references to unnamed-package classes `un` and `f70`.
  - `40` `method does not override`, `20` `Intent(...)` constructor and `5` `cannot be converted to Context` errors, `13` `anonymous class implements interface; cannot have arguments`, `15` anonymous-class conversion errors and `1` ambiguous `setText` (inference): cascades from activities extending unresolved unnamed-package bases (`vi` = R8-merged AppCompat activity, `y50`) and from unresolved anonymous supertypes (`v11`, `z11`).
- **Limit**: JLS 7.5 forbids importing or naming unnamed-package types from a named package, so `import defpackage.*` (JADX's naming convention) can never resolve against the APK-derived jar, and the R8 library classes have no clean source to substitute. Further progress requires either reconstructing those collaborators into named packages (large scope; most are library code), or relocating the jar's unnamed-package classes into `defpackage/` with a bytecode remapper (rewrites every class file, so it is outside the current "remove-entries-only" classpath rule and not done here).

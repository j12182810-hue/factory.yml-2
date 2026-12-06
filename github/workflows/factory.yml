name: 🚀 Universal APK Factory (Any GitHub Repo)

on:
  workflow_dispatch:
    inputs:
      repo_url:
        description: 'Paste your GitHub Repo URL (or username/repo-name)'
        required: true
        type: string
      app_name:
        description: 'App Name for your Home Screen (Optional)'
        required: false
        type: string
      orientation:
        description: 'Screen Orientation (unspecified / portrait / landscape)'
        required: false
        default: 'unspecified'
        type: string

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: 0. Checkout APK Factory (Reads Gallery Images Uploaded Here)
        uses: actions/checkout@v4
        with:
          path: factory_repo

      - name: 1. Clone Target Repo (Public & Private Safe)
        env:
          GH_TOKEN: ${{ secrets.GH_TOKEN }}
        run: |
          CLEAN_REPO=$(echo "${{ inputs.repo_url }}" | tr -d '[:space:]' \
            | sed -E 's|^https?://github\.com/||' \
            | sed -E 's|^github\.com/||' \
            | sed -E 's|/tree/.*$||' \
            | sed -E 's|/blob/.*$||' \
            | sed -E 's|\.git$||' \
            | sed -E 's|/$||')

          OWNER=$(echo "$CLEAN_REPO" | cut -d'/' -f1)
          REPO_ONLY=$(echo "$CLEAN_REPO" | cut -d'/' -f2)
          CLEAN_REPO="${OWNER}/${REPO_ONLY}"

          echo "CLEAN_REPO=$CLEAN_REPO" >> $GITHUB_ENV
          echo "REPO_ONLY=$REPO_ONLY" >> $GITHUB_ENV
          echo "🔍 Target Repository: $CLEAN_REPO"

          export GIT_TERMINAL_PROMPT=0

          CLONED=0
          if [ -n "$GH_TOKEN" ]; then
            echo "🔐 Attempting authenticated clone with GH_TOKEN..."
            if git clone "https://x-access-token:${GH_TOKEN}@github.com/${CLEAN_REPO}.git" target_app; then
              CLONED=1
            else
              echo "⚠️ Authenticated clone failed. Trying public clone fallback..."
              rm -rf target_app
            fi
          fi

          if [ "$CLONED" -eq 0 ]; then
            if ! git clone "https://github.com/${CLEAN_REPO}.git" target_app; then
              echo "::error::❌ Could not clone 'https://github.com/${CLEAN_REPO}'. Make sure the repo is Public or GH_TOKEN secret is set."
              exit 1
            fi
          fi

          cd target_app

          # Auto-switch branch if default branch only has README.md
          FILE_COUNT=$(ls -A1 | grep -v '^\.git$' | grep -v -i '^readme' | wc -l)
          if [ "$FILE_COUNT" -eq 0 ]; then
            git fetch --all
            OTHER_BRANCH=$(git branch -r | grep -v 'HEAD' | grep -v "$(git rev-parse --abbrev-ref HEAD)" | head -n 1 | xargs)
            if [ -n "$OTHER_BRANCH" ]; then
              echo "🔀 Switching to active branch: $OTHER_BRANCH"
              git checkout -f "${OTHER_BRANCH#origin/}"
            fi
          fi

          # Auto-unzip if user uploaded an AI Studio .zip export
          ZIP_FILE=$(find . -maxdepth 2 -name "*.zip" | head -n 1)
          if [ -n "$ZIP_FILE" ]; then
            echo "📦 Unzipping archive: $ZIP_FILE"
            unzip -o "$ZIP_FILE"
          fi

      - name: 2. Detect Project Type
        id: detect
        working-directory: ./target_app
        run: |
          PROJECT_TYPE=""
          PROJECT_DIR="."

          # 1. Flutter
          PUBSPEC=$(find . -maxdepth 3 -name "pubspec.yaml" ! -path "*/.*" | head -n 1)
          if [ -n "$PUBSPEC" ] && grep -q "flutter:" "$PUBSPEC"; then
            PROJECT_TYPE="flutter"
            PROJECT_DIR=$(dirname "$PUBSPEC")
          fi

          # 2. Node-based Mobile / Web (React Native, Expo, Cordova, Capacitor, Web)
          if [ -z "$PROJECT_TYPE" ]; then
            PKG_PATH=$(find . -maxdepth 4 -name "package.json" ! -path "*/node_modules/*" ! -path "*/android/*" | head -n 1)
            if [ -n "$PKG_PATH" ]; then
              PROJECT_DIR=$(dirname "$PKG_PATH")
              if grep -qE '"(react-native|expo)"' "$PKG_PATH"; then
                PROJECT_TYPE="react-native"
              elif grep -qE '"cordova(-android)?"' "$PKG_PATH" || [ -f "$PROJECT_DIR/config.xml" ]; then
                PROJECT_TYPE="cordova"
              elif grep -q '"@capacitor/core"' "$PKG_PATH" || [ -f "$PROJECT_DIR/capacitor.config.ts" ] || [ -f "$PROJECT_DIR/capacitor.config.json" ] || [ -f "$PROJECT_DIR/capacitor.config.js" ]; then
                PROJECT_TYPE="capacitor"
              else
                PROJECT_TYPE="web-node"
              fi
            fi
          fi

          # 3. Native Android (Gradle / Kotlin / Java)
          if [ -z "$PROJECT_TYPE" ]; then
            GRADLE_FILE=$(find . -maxdepth 3 \( -name "settings.gradle" -o -name "settings.gradle.kts" -o -name "gradlew" \) ! -path "*/.*" | head -n 1)
            if [ -n "$GRADLE_FILE" ]; then
              PROJECT_TYPE="native-android"
              PROJECT_DIR=$(dirname "$GRADLE_FILE")
            else
              MANIFEST_FILE=$(find . -maxdepth 4 -name "AndroidManifest.xml" ! -path "*/build/*" | head -n 1)
              if [ -n "$MANIFEST_FILE" ]; then
                PROJECT_TYPE="native-android"
                PROJECT_DIR="."
              fi
            fi
          fi

          # 4. Static HTML/JS/CSS
          if [ -z "$PROJECT_TYPE" ]; then
            HTML_FILE=$(find . -maxdepth 4 -name "*.html" ! -path "*/node_modules/*" | head -n 1)
            if [ -n "$HTML_FILE" ]; then
              PROJECT_TYPE="web-static"
              PROJECT_DIR=$(dirname "$HTML_FILE")
            fi
          fi

          if [ -z "$PROJECT_TYPE" ]; then
            echo "::error::❌ Unsupported repository ($CLEAN_REPO): No Android, Flutter, React Native, Cordova, package.json, or .html entry point found."
            exit 1
          fi

          echo "project_type=$PROJECT_TYPE" >> $GITHUB_OUTPUT
          echo "project_dir=$PROJECT_DIR" >> $GITHUB_OUTPUT
          echo "🧭 Detected Project Type: $PROJECT_TYPE (in $PROJECT_DIR)"

      - name: 3. Setup Java 21
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: 4. Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: 5. Setup Node.js 20
        if: ${{ steps.detect.outputs.project_type != 'flutter' && steps.detect.outputs.project_type != 'native-android' }}
        uses: actions/setup-node@v4
        with:
          node-version: 20

      - name: 6. Setup Flutter
        if: ${{ steps.detect.outputs.project_type == 'flutter' }}
        uses: subosito/flutter-action@v2
        with:
          channel: 'stable'

      - name: 7A. Build Native Android Repo -> APK
        if: ${{ steps.detect.outputs.project_type == 'native-android' }}
        working-directory: ./target_app
        run: |
          cd "${{ steps.detect.outputs.project_dir }}"
          yes | sdkmanager --licenses >/dev/null 2>&1 || true

          if [ -n "$ANDROID_HOME" ] && [ ! -f "local.properties" ]; then
            echo "sdk.dir=$ANDROID_HOME" > local.properties
          fi

          if [ -f "gradlew" ]; then
            chmod +x gradlew
            ./gradlew assembleDebug --no-daemon || ./gradlew assembleRelease --no-daemon
          else
            gradle assembleDebug --no-daemon
          fi

      - name: 7B. Build Flutter Repo -> APK
        if: ${{ steps.detect.outputs.project_type == 'flutter' }}
        working-directory: ./target_app
        run: |
          cd "${{ steps.detect.outputs.project_dir }}"
          yes | sdkmanager --licenses >/dev/null 2>&1 || true
          flutter pub get
          flutter build apk --release || flutter build apk --debug

      - name: 7C. Build React Native / Expo Repo -> APK
        if: ${{ steps.detect.outputs.project_type == 'react-native' }}
        working-directory: ./target_app
        env:
          CI: false
        run: |
          cd "${{ steps.detect.outputs.project_dir }}"
          npm config set legacy-peer-deps true
          npm install --legacy-peer-deps

          # If Expo project without android/ folder, run prebuild
          if [ ! -d "android" ] && grep -q '"expo"' package.json; then
            # Ensure android.package exists in app.json for non-interactive prebuild
            if [ -f "app.json" ]; then
              node -e '
                const fs = require("fs");
                const cfg = JSON.parse(fs.readFileSync("app.json", "utf8"));
                cfg.expo = cfg.expo || {};
                cfg.expo.android = cfg.expo.android || {};
                if (!cfg.expo.android.package) {
                  const slug = (process.env.REPO_ONLY || "app").replace(/[^a-zA-Z0-9]/g, "").toLowerCase() || "app";
                  cfg.expo.android.package = "com.aistudio." + slug;
                  fs.writeFileSync("app.json", JSON.stringify(cfg, null, 2));
                }
              '
            fi
            npx expo prebuild --platform android --non-interactive
          fi

          if [ ! -d "android" ]; then
            echo "::error::❌ React Native android/ directory not found and Expo prebuild was not applicable."
            exit 1
          fi

          cd android
          [ -n "$ANDROID_HOME" ] && echo "sdk.dir=$ANDROID_HOME" > local.properties
          chmod +x gradlew
          ./gradlew assembleDebug --no-daemon

      - name: 7D. Build Cordova Repo -> APK
        if: ${{ steps.detect.outputs.project_type == 'cordova' }}
        working-directory: ./target_app
        run: |
          cd "${{ steps.detect.outputs.project_dir }}"
          npm config set legacy-peer-deps true
          npm install --legacy-peer-deps
          if [ ! -d "platforms/android" ]; then
            npx cordova platform add android --no-interactive || true
          fi
          npx cordova build android --debug

      - name: 7E. Build Web / AI Studio / 2D-3D Game / Static HTML -> APK (Capacitor)
        if: ${{ steps.detect.outputs.project_type == 'capacitor' || steps.detect.outputs.project_type == 'web-node' || steps.detect.outputs.project_type == 'web-static' }}
        working-directory: ./target_app
        env:
          GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
          APP_TITLE_INPUT: ${{ inputs.app_name }}
          ORIENTATION_INPUT: ${{ inputs.orientation }}
          PROJECT_TYPE: ${{ steps.detect.outputs.project_type }}
          CI: false
        run: |
          WORKSPACE_ROOT=$(cd .. && pwd)
          cd "${{ steps.detect.outputs.project_dir }}"
          npm config set legacy-peer-deps true

          if [ "$PROJECT_TYPE" != "web-static" ]; then
            cat <<EOF > .env.local
          GEMINI_API_KEY=$GEMINI_API_KEY
          API_KEY=$GEMINI_API_KEY
          VITE_GEMINI_API_KEY=$GEMINI_API_KEY
          VITE_API_KEY=$GEMINI_API_KEY
          REACT_APP_GEMINI_API_KEY=$GEMINI_API_KEY
          EOF
            cp .env.local .env

            npm install --legacy-peer-deps

            # Auto-detect missing Three.js / WebGL libraries
            if grep -rqE "from ['\"]three['\"]|import.*three" src/ . 2>/dev/null; then
              if ! grep -q '"three"' package.json; then
                echo "🎮 Detected Three.js imports missing from package.json. Installing three..."
                npm install three @types/three --legacy-peer-deps
              fi
            fi

            # Relax strict TypeScript checks
            if [ -f "tsconfig.json" ]; then
              node -e '
                const fs = require("fs");
                let raw = fs.readFileSync("tsconfig.json", "utf8");
                raw = raw.replace(/"strict"\s*:\s*true/g, "\"strict\": false")
                         .replace(/"noUnusedLocals"\s*:\s*true/g, "\"noUnusedLocals\": false")
                         .replace(/"noUnusedParameters"\s*:\s*true/g, "\"noUnusedParameters\": false");
                fs.writeFileSync("tsconfig.json", raw);
              ' || true
            fi

            # Framework-aware build
            if grep -q '"next"' package.json; then
              # Enable static export for Next.js if not already configured
              for NC in next.config.js next.config.mjs next.config.ts; do
                if [ -f "$NC" ] && ! grep -q "output:" "$NC"; then
                  echo "⚙️ Patching $NC for static export..."
                  node -e '
                    const fs = require("fs");
                    let c = fs.readFileSync(process.argv[1], "utf8");
                    c = c.replace(/(nextConfig\s*=\s*\{)/, "$1 output: \"export\", images: { unoptimized: true },");
                    fs.writeFileSync(process.argv[1], c);
                  ' "$NC" || true
                fi
              done
              npm run build || npx next build || true
            elif grep -q '"vite"' package.json; then
              npx vite build --base=./ || npm run build || true
            elif grep -q '"react-scripts"' package.json; then
              PUBLIC_URL=. npm run build || true
            else
              npm run build || true
            fi

            # Smart web output directory detection (supports Vite, CRA, Next, Angular, Nuxt, SvelteKit)
            WEB_DIR=""
            for CANDIDATE in "dist" "build" "out" ".output/public" "www" "public"; do
              if [ -f "$CANDIDATE/index.html" ]; then
                WEB_DIR="$CANDIDATE"
                break
              fi
            done

            if [ -z "$WEB_DIR" ] && [ -d "dist" ]; then
              NESTED_HTML=$(find dist -maxdepth 3 -name "index.html" | head -n 1)
              if [ -n "$NESTED_HTML" ]; then
                WEB_DIR=$(dirname "$NESTED_HTML")
              fi
            fi

            if [ -z "$WEB_DIR" ]; then
              echo "⚠️ Bundler output not found, falling back to static asset bundling..."
              mkdir -p dist
              find . -maxdepth 1 ! -name 'dist' ! -name 'node_modules' ! -name '.git' ! -name '.' -exec cp -r {} dist/ \;
              WEB_DIR="dist"
            fi
          else
            mkdir -p dist
            find . -maxdepth 1 ! -name 'dist' ! -name '.git' ! -name '.' -exec cp -r {} dist/ \;
            if [ ! -f "dist/index.html" ]; then
              FIRST_HTML=$(find dist -maxdepth 1 -name "*.html" | head -n 1)
              [ -n "$FIRST_HTML" ] && cp "$FIRST_HTML" dist/index.html
            fi
            npm init -y
            WEB_DIR="dist"
          fi

          echo "📦 Using Web Directory: $WEB_DIR"

          # Safely Inject process.env & fix root-relative paths
          export WEB_DIR
          if [ -f "$WEB_DIR/index.html" ]; then
            node -e '
              const fs = require("fs");
              const file = process.env.WEB_DIR + "/index.html";
              const key = (process.env.GEMINI_API_KEY || "").replace(/\\/g, "\\\\").replace(/'\''/g, "\\'\''");
              let html = fs.readFileSync(file, "utf8");

              const injection = `<script>window.process=window.process||{env:{}};window.process.env.GEMINI_API_KEY='\''${key}'\'';window.process.env.API_KEY='\''${key}'\'';</script>`;

              if (/<head[^>]*>/i.test(html)) {
                html = html.replace(/<head[^>]*>/i, (match) => match + injection);
              } else {
                html = injection + html;
              }

              html = html.replace(/(src|href)="\/(?!\/)/g, "$1=\"./");
              fs.writeFileSync(file, html, "utf8");
              console.log("✅ Injected environment polyfill and fixed asset paths in " + file);
            '
          fi

          # Setup Capacitor (install v6 if not already installed)
          if ! grep -q '"@capacitor/core"' package.json 2>/dev/null; then
            npm install @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6 --legacy-peer-deps
          elif ! grep -q '"@capacitor/android"' package.json 2>/dev/null; then
            npm install @capacitor/android --legacy-peer-deps
          fi

          APP_TITLE="$APP_TITLE_INPUT"
          if [ -z "$APP_TITLE" ]; then APP_TITLE="$REPO_ONLY"; fi
          PACKAGE_ID="app$(echo "$REPO_ONLY" | tr -cd '[:alnum:]' | tr '[:upper:]' '[:lower:]')"
          if [ -z "$PACKAGE_ID" ] || [ "$PACKAGE_ID" = "app" ]; then PACKAGE_ID="aistudioapp"; fi

          if [ "$PROJECT_TYPE" != "capacitor" ] || [ ! -f "capacitor.config.json" ] && [ ! -f "capacitor.config.ts" ]; then
            rm -f capacitor.config.ts capacitor.config.js
            jq -n \
              --arg appId "com.aistudio.$PACKAGE_ID" \
              --arg appName "$APP_TITLE" \
              --arg webDir "$WEB_DIR" \
              '{
                appId: $appId,
                appName: $appName,
                webDir: $webDir,
                android: {
                  allowMixedContent: true,
                  captureInput: true,
                  webContentsDebuggingEnabled: true
                },
                server: {
                  androidScheme: "https",
                  cleartext: true
                }
              }' > capacitor.config.json
          fi

          rm -rf android
          npx cap add android
          npx cap sync android

          # Safely Patch AndroidManifest.xml (properly indented for YAML)
          MANIFEST="android/app/src/main/AndroidManifest.xml"
          if [ -f "$MANIFEST" ]; then
            node -e '
              const fs = require("fs");
              const file = "android/app/src/main/AndroidManifest.xml";
              let xml = fs.readFileSync(file, "utf8");
              const orient = process.env.ORIENTATION_INPUT || "unspecified";

              xml = xml.replace(/<application\b([^>]*?)>/, (match, attrs) => {
                if (!attrs.includes("usesCleartextTraffic")) attrs += " android:usesCleartextTraffic=\"true\"";
                if (!attrs.includes("hardwareAccelerated")) attrs += " android:hardwareAccelerated=\"true\"";
                if (!attrs.includes("largeHeap")) attrs += " android:largeHeap=\"true\"";
                return `<application${attrs}>`;
              });

              xml = xml.replace(/<activity\b([^>]*?)>/, (match, attrs) => {
                if (!attrs.includes("screenOrientation")) attrs += ` android:screenOrientation="${orient}"`;
                return `<activity${attrs}>`;
              });

              const perms = [
                "<uses-permission android:name=\"android.permission.ACCESS_NETWORK_STATE\" />",
                "<uses-permission android:name=\"android.permission.CAMERA\" />",
                "<uses-permission android:name=\"android.permission.RECORD_AUDIO\" />",
                "<uses-permission android:name=\"android.permission.MODIFY_AUDIO_SETTINGS\" />",
                "<uses-permission android:name=\"android.permission.ACCESS_FINE_LOCATION\" />",
                "<uses-permission android:name=\"android.permission.ACCESS_COARSE_LOCATION\" />",
                "<uses-permission android:name=\"android.permission.VIBRATE\" />",
                "<uses-permission android:name=\"android.permission.HIGH_SAMPLING_RATE_SENSORS\" />",
                "<uses-feature android:glEsVersion=\"0x00030000\" android:required=\"false\" />",
                "<uses-feature android:name=\"android.hardware.camera\" android:required=\"false\" />",
                "<uses-feature android:name=\"android.hardware.microphone\" android:required=\"false\" />",
                "<uses-feature android:name=\"android.hardware.sensor.accelerometer\" android:required=\"false\" />",
                "<uses-feature android:name=\"android.hardware.sensor.gyroscope\" android:required=\"false\" />",
                "</manifest>"
              ].join("\n    ");

              xml = xml.replace(/<\/manifest>/, perms);
              fs.writeFileSync(file, xml, "utf8");
              console.log("✅ Patched AndroidManifest.xml safely!");
            '
          fi

          # Auto-Crop Gallery Image into Full-Bleed Icon
          ICON_SRC=$(find "$WORKSPACE_ROOT/factory_repo" -maxdepth 2 -type f \
            \( -iname "*.png" -o -iname "*.jpg" -o -iname "*.jpeg"

> [!IMPORTANT]
> Some repositories are excluded from this list

# .github
```diff
diff --git a/.github/workflows/requesttimeout.pages.dev.yml b/.github/workflows/requesttimeout.pages.dev.yml
deleted file mode 100644
index e754e2d..0000000
--- a/.github/workflows/requesttimeout.pages.dev.yml
+++ /dev/null
@@ -1,29 +0,0 @@
-name: requesttimeout.pages.dev
-
-on:
-  push:
-    paths:
-      - "RequestTimeout/.github/requesttimeout.pages.dev/**"
-  workflow_dispatch:
-  schedule:
-    - cron: "0 * * * *" # Runs each hour
-
-jobs:
-  j1:
-    runs-on: ubuntu-latest
-
-    steps:
-      - name: s1
-        uses: actions/checkout@v4
-
-      - name: s2
-        uses: actions/setup-node@v4
-        with:
-          node-version: 22
-
-      - name: d
-        working-directory: ./
-        run: npx wrangler pages deploy ./requesttimeout.pages.dev --project-name=requesttimeout
-        env:
-          CLOUDFLARE_API_TOKEN: ${{ secrets.CF_PAT }}
-          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CF_ID }}
```
# localS
```diff
diff --git a/LICENSE.md b/LICENSE.md
index d2fe92c..857a8ac 100644
--- a/LICENSE.md
+++ b/LICENSE.md
@@ -1,6 +1,6 @@
 # All Rights Reserved
 
-Copyright (c) 2026 [Request Timeout](https://github.com/RequestTimeout)
+Copyright (c) YEAR [Request Timeout](https://github.com/RequestTimeout)
 
 All rights reserved.
```
# CurlS
```diff
diff --git a/HowTo.md b/HowTo.md
index 27cd68d..415ce8c 100644
--- a/HowTo.md
+++ b/HowTo.md
@@ -5,8 +5,7 @@
 > Some Features Might Not Work On MacOS or Linux.
 
 ### Installation
-Click here to [download CurlS.py](https://raw.githubusercontent.com/RequestTimeout/CurlS/main/src/CurlS.py), OR go to /RequestTimeout/CurlS/src/CurlS.py
-and download the file.
+Go to /RequestTimeout/CurlS/src/CurlS.py and download the file.
 
 ---
 Then drop the .py file somewhere accessible, like:
```
# RandG
```diff
diff --git a/LICENSE.md b/LICENSE.md
index d2fe92c..857a8ac 100644
--- a/LICENSE.md
+++ b/LICENSE.md
@@ -1,6 +1,6 @@
 # All Rights Reserved
 
-Copyright (c) 2026 [Request Timeout](https://github.com/RequestTimeout)
+Copyright (c) YEAR [Request Timeout](https://github.com/RequestTimeout)
 
 All rights reserved.
```
# Jsonify
```diff
diff --git a/LICENSE.md b/LICENSE.md
index d2fe92c..857a8ac 100644
--- a/LICENSE.md
+++ b/LICENSE.md
@@ -1,6 +1,6 @@
 # All Rights Reserved
 
-Copyright (c) 2026 [Request Timeout](https://github.com/RequestTimeout)
+Copyright (c) YEAR [Request Timeout](https://github.com/RequestTimeout)
 
 All rights reserved.
```
# FibF
```diff
diff --git a/LICENSE.md b/LICENSE.md
index d2fe92c..857a8ac 100644
--- a/LICENSE.md
+++ b/LICENSE.md
@@ -1,6 +1,6 @@
 # All Rights Reserved
 
-Copyright (c) 2026 [Request Timeout](https://github.com/RequestTimeout)
+Copyright (c) YEAR [Request Timeout](https://github.com/RequestTimeout)
 
 All rights reserved.
```
# RegexIt
```diff
diff --git a/LICENSE.md b/LICENSE.md
index d2fe92c..857a8ac 100644
--- a/LICENSE.md
+++ b/LICENSE.md
@@ -1,6 +1,6 @@
 # All Rights Reserved
 
-Copyright (c) 2026 [Request Timeout](https://github.com/RequestTimeout)
+Copyright (c) YEAR [Request Timeout](https://github.com/RequestTimeout)
 
 All rights reserved.
```
# Refs
```diff
diff --git a/LICENSE.md b/LICENSE.md
index d2fe92c..857a8ac 100644
--- a/LICENSE.md
+++ b/LICENSE.md
@@ -1,6 +1,6 @@
 # All Rights Reserved
 
-Copyright (c) 2026 [Request Timeout](https://github.com/RequestTimeout)
+Copyright (c) YEAR [Request Timeout](https://github.com/RequestTimeout)
 
 All rights reserved.
```
# RElog
```diff
diff --git a/LICENSE.md b/LICENSE.md
index d2fe92c..857a8ac 100644
--- a/LICENSE.md
+++ b/LICENSE.md
@@ -1,6 +1,6 @@
 # All Rights Reserved
 
-Copyright (c) 2026 [Request Timeout](https://github.com/RequestTimeout)
+Copyright (c) YEAR [Request Timeout](https://github.com/RequestTimeout)
 
 All rights reserved.
```

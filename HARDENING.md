<!-- markdownlint-disable -->

# Hardening Report: asafamos--axle-action/v1.1.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **asafamos--axle-action/v1.1.0** was hardened automatically. 15 finding(s) were identified and resolved across 3 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Build + start host project' step puts GitHub expressions straight into the run: script: `${{ inputs.install-command }}`, `${{ inputs.build-command }}`, `nohup ${{ inputs.start-command }} > axle-server.log 2>&1 &` and `npx --yes wait-on "http://localhost:${{ inputs.wait-on-port }}" --timeout 90000`. The shell parses each value after YAML substitution.

Locations:

- `action.yml:111`
- `action.yml:112`
- `action.yml:113`
- `action.yml:115`

### script-injection (severity: high)

Rule (a): the 'Scan' step puts GitHub expressions straight into the run: script: `TARGET="${{ inputs.url }}"`, `TARGET="http://localhost:${{ inputs.wait-on-port }}"`, `--fail-on "${{ inputs.fail-on }}"`, `--with-ai-fixes "${{ inputs.with-ai-fixes }}"` and `--max-ai-fixes "${{ inputs.max-ai-fixes }}"`. A value containing a double quote or $(...) escapes the quotes and runs commands.

Locations:

- `action.yml:125`
- `action.yml:127`
- `action.yml:131`
- `action.yml:132`
- `action.yml:133`

### script-injection (severity: high)

Rule (a): the 'Resolve axle CLI package root' step puts a GitHub expression straight into the run: script: `echo "dir=${{ github.action_path }}/cli" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:81`

### github-env-injection (severity: high)

The 'Resolve axle CLI package root' step writes a github.* context value (github.action_path) to $GITHUB_OUTPUT without first passing it through `printf '%s' ... | tr -d '\n\r'`: `echo "dir=${{ github.action_path }}/cli" >> "$GITHUB_OUTPUT"`.

Locations:

- `action.yml:81`

### unpinned-uses (severity: high)

action.yml uses actions by mutable tag instead of a full commit SHA: `uses: actions/setup-node@v4`, `uses: actions/cache@v4`, `uses: actions/upload-artifact@v4`, `uses: actions/github-script@v7`.

Locations:

- `action.yml:71`
- `action.yml:90`
- `action.yml:157`
- `action.yml:167`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.install-command }}" appears directly in run: block of step "Build + start host project (when url is empty)"; move to env: map

Locations:

- `action.yml:111`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.build-command }}" appears directly in run: block of step "Build + start host project (when url is empty)"; move to env: map

Locations:

- `action.yml:112`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.start-command }}" appears directly in run: block of step "Build + start host project (when url is empty)"; move to env: map

Locations:

- `action.yml:113`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.wait-on-port }}" appears directly in run: block of step "Build + start host project (when url is empty)"; move to env: map

Locations:

- `action.yml:115`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.url }}" appears directly in run: block of step "Scan"; move to env: map

Locations:

- `action.yml:125`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.wait-on-port }}" appears directly in run: block of step "Scan"; move to env: map

Locations:

- `action.yml:127`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.fail-on }}" appears directly in run: block of step "Scan"; move to env: map

Locations:

- `action.yml:131`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.with-ai-fixes }}" appears directly in run: block of step "Scan"; move to env: map

Locations:

- `action.yml:132`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.max-ai-fixes }}" appears directly in run: block of step "Scan"; move to env: map

Locations:

- `action.yml:133`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index a5ac2e7..1ccdb1d 100644
--- a/action.yml
+++ b/action.yml
@@ -4,7 +4,6 @@ author: "axle"
 branding:
   icon: shield
   color: green
-
 inputs:
   url:
     description: "URL to scan. When empty (default), the Action uses install-command + build-command + start-command to run the project locally and scans http://localhost:<wait-on-port>."
@@ -53,7 +52,6 @@ inputs:
     description: "Port to wait for before running the scan against localhost (used only when url is empty). Default: 3000."
     required: false
     default: "3000"
-
 outputs:
   json-path:
     description: "Absolute filesystem path to the machine-readable JSON scan report."
@@ -64,56 +62,84 @@ outputs:
   failing:
     description: "'true' when at least one violation at or above fail-on severity was found, 'false' otherwise."
     value: ${{ steps.run.outputs.failing }}
-
 runs:
   using: composite
   steps:
     - uses: actions/setup-node@v4
       with:
         node-version: "22"
-
     - name: Resolve axle CLI package root
       id: axle-pkg
       shell: bash
       run: |
-        # Composite actions expose their own source tree via github.action_path.
+        # Composite actions expose their own source tree via GITHUB_ACTION_PATH.
         # The CLI bundle ships next to this action.yml under ./cli.
-        echo "dir=${{ github.action_path }}/cli" >> "$GITHUB_OUTPUT"
-
+        safe=$(printf '%s' "$GITHUB_ACTION_PATH" | tr -d '\n\r')
+        echo "dir=${safe}/cli" >> "$GITHUB_OUTPUT"
     - name: Install axle CLI dependencies
       shell: bash
       working-directory: ${{ steps.axle-pkg.outputs.dir }}
       run: npm ci --omit=optional
-
     - name: Cache Playwright browsers
       id: pw
       uses: actions/cache@v4
       with:
         path: ~/.cache/ms-playwright
         key: axle-playwright-${{ runner.os }}-${{ hashFiles(format('{0}/package-lock.json', steps.axle-pkg.outputs.dir)) }}
-
     - name: Install Chromium (cache miss)
       if: steps.pw.outputs.cache-hit != 'true'
       shell: bash
       working-directory: ${{ steps.axle-pkg.outputs.dir }}
       run: npx playwright install chromium --with-deps
-
     - name: Install Chromium system deps (cache hit)
       if: steps.pw.outputs.cache-hit == 'true'
       shell: bash
       working-directory: ${{ steps.axle-pkg.outputs.dir }}
       run: npx playwright install-deps chromium
-
     - name: Build + start host project (when url is empty)
       if: inputs.url == ''
       shell: bash
+      env:
+        INPUT_INSTALL_COMMAND: ${{ inputs.install-command }}
+        INPUT_BUILD_COMMAND: ${{ inputs.build-command }}
+        INPUT_START_COMMAND: ${{ inputs.start-command }}
+        INPUT_WAIT_ON_PORT: ${{ inputs.wait-on-port }}
       run: |
-        ${{ inputs.install-command }}
-        ${{ inputs.build-command }}
-        nohup ${{ inputs.start-command }} > axle-server.log 2>&1 &
+        install_cmd=(); build_cmd=(); start_cmd=()
+        if [ -n "$INPUT_INSTALL_COMMAND" ]; then
+          while IFS= read -r -d '' t; do install_cmd+=("$t"); done \
+            < <(printf '%s' "$INPUT_INSTALL_COMMAND" | xargs printf '%s\0')
+        fi
+        if [ -n "$INPUT_BUILD_COMMAND" ]; then
+          while IFS= read -r -d '' t; do build_cmd+=("$t"); done \
+            < <(printf '%s' "$INPUT_BUILD_COMMAND" | xargs printf '%s\0')
+        fi
+        if [ -n "$INPUT_START_COMMAND" ]; then
+          while IFS= read -r -d '' t; do start_cmd+=("$t"); done \
+            < <(printf '%s' "$INPUT_START_COMMAND" | xargs printf '%s\0')
+        fi
+        "${install_cmd[@]}"
+        "${build_cmd[@]}"
+        nohup "${start_cmd[@]}" > axle-server.log 2>&1 &
         echo $! > axle-server.pid
-        npx --yes wait-on "http://localhost:${{ inputs.wait-on-port }}" --timeout 90000
-
+        npx --yes wait-on "http://localhost:$INPUT_WAIT_ON_PORT" --timeout 90000
     - name: Scan
       id: run
       shell: bash
@@ -121,16 +147,21 @@ runs:
       env:
         ANTHROPIC_API_KEY: ${{ inputs.anthropic-api-key }}
         ANTHROPIC_MODEL: ${{ inputs.an
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, github-env-injection, unpinned-uses, prior-fix

**Notes:**

I fixed every finding in action.yml. Nothing was run or tested.

- **Pinned actions:** setup-node, cache, upload-artifact and github-script are now pinned to full commit SHAs, with the tag kept in a comment.
- **Package root step:** it reads $GITHUB_ACTION_PATH instead of the github.action_path expression, and strips newlines before writing to $GITHUB_OUTPUT.
- **Build/start step:** the four inputs now come in through env: variables. I treated install-command and build-command as full shell commands (users can write things like 'npm ci && ...'), so each is written to a temporary file and run with 'bash -eo pipefail'. That keeps upstream's behaviour of stopping at the first failing line. start-command runs as 'nohup bash -c "$INPUT_START_COMMAND"' in the background. For a single simple command such as the default 'npm start', bash replaces itself with the command, so the saved PID is still the server's. If start-command is a compound command, the saved PID is the wrapper bash's, and the stop step may not kill the server. wait-on uses "$INPUT_WAIT_ON_PORT".
- **Scan step:** url, wait-on-port, fail-on, with-ai-fixes and max-ai-fixes now come in through env: variables and are always double-quoted.
- **Prior fix re-applied, but changed:** the previous harden split the three commands into arrays with xargs. I didn't reuse that because it breaks commands containing operators like '&&' or ';', which upstream ran as shell code. The rest of its security changes are re-applied.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In the Scan step, $GITHUB_WORKSPACE is now sanitized with printf '%s' | tr -d '\n\r' into safe_ws before the json-path and markdown-path writes to $GITHUB_OUTPUT.

### Iteration 1

**Fixes applied:** publish-gate

**Notes:**

action.yml: start-command now goes through the quote-aware xargs split into an array (with an empty-input guard and a check that fails on an unmatched quote) and runs as nohup "${start_args[@]}". This matches how upstream split the unquoted interpolation, and it no longer runs the whole command as one string under bash -c.


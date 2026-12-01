<!-- markdownlint-disable -->

# Hardening Report: rmeneely--update-yaml/v1.0.5

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rmeneely--update-yaml/v1.0.5** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Composite step uses a mutable tag instead of a full commit SHA: 'uses: actions/setup-python@v4'.

Locations:

- `action.yml:23`

### script-injection (severity: high)

Rule (a): expressions are placed straight into the run: script, unquoted: 'python ${{ github.action_path }}/update-yaml.py -i ${{ inputs.infile }} -V "${{ inputs.varlist }}" > ${{ github.action_path }}/.update-yaml.tmp'. A caller-controlled inputs.infile or inputs.varlist can inject shell commands. Move these values into env: variables and expand them in double quotes.

Locations:

- `action.yml:26`

### script-injection (severity: high)

Rule (a): expressions are placed straight into the run: script: 'updated=$((diff ${{ inputs.infile }} ${{ github.action_path }}/.update-yaml.tmp || true) ...' and 'mv ${{ github.action_path }}/.update-yaml.tmp ${{ inputs.infile }}'. inputs.infile is controlled by the caller and goes into the shell unquoted. Use env: variables with double-quoted expansion.

Locations:

- `action.yml:29`
- `action.yml:32`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.infile }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:28`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.varlist }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:28`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.infile }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.infile }}" appears directly in run: block of step ""; move to env: map

Locations:

- `action.yml:30`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 5811a25..5a250d4 100644
--- a/action.yml
+++ b/action.yml
@@ -20,16 +20,38 @@ outputs:
 runs:
   using: "composite"
   steps:
     - uses: actions/setup-python@v4
       with:
         python-version: '3.9'
-    - run: 
-        python ${{ github.action_path }}/update-yaml.py -i ${{ inputs.infile }} -V "${{ inputs.varlist }}" > ${{ github.action_path }}/.update-yaml.tmp
+    - env:
+        ACTION_PATH: ${{ github.action_path }}
+        INPUT_INFILE: ${{ inputs.infile }}
+        INPUT_VARLIST: ${{ inputs.varlist }}
+      run: |
+        python "$ACTION_PATH/update-yaml.py" -i "$INPUT_INFILE" -V "$INPUT_VARLIST" > "$ACTION_PATH/.update-yaml.tmp"
       shell: bash
-    - run: >
-        updated=$((diff ${{ inputs.infile }} ${{ github.action_path }}/.update-yaml.tmp || true) | wc -l | sed -e 's/ //g') ;
-        if [ $updated = 0 ]; then updated='false' ; else updated='true' ; fi ;
-        echo "updated=${updated}" >> $GITHUB_OUTPUT ;
-        mv ${{ github.action_path }}/.update-yaml.tmp ${{ inputs.infile }}
+    - env:
+        ACTION_PATH: ${{ github.action_path }}
+        INPUT_INFILE: ${{ inputs.infile }}
+      run: >
+        updated=$((diff "$INPUT_INFILE" "$ACTION_PATH/.update-yaml.tmp" || true) | wc -l | sed -e 's/ //g') ; if [ $updated = 0 ]; then updated='false' ; else updated='true' ; fi ; echo "updated=${updated}" >> $GITHUB_OUTPUT ; mv "$ACTION_PATH/.update-yaml.tmp" "$INPUT_INFILE"
+
       shell: bash
       id: update-yaml

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, static-inline-injection, prior-fix

**Notes:**

Pinned actions/setup-python to commit 7f4fc3e22c37d6ff65e88745f38bd3157c663f7c (v4). Moved github.action_path, inputs.infile and inputs.varlist out of both run: scripts into env: variables and expanded them in double quotes. infile is a single file path and varlist was already quoted upstream, so each still reaches the command as the same single argument. I also quoted $GITHUB_OUTPUT and $updated. This re-applies what the previous harden patch did.


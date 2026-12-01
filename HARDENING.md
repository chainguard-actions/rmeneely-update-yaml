<!-- markdownlint-disable -->

# Hardening Report: rmeneely--update-yaml/v1.0.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **rmeneely--update-yaml/v1.0.4** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml points to an action by a version tag, not a full 40-character commit SHA: 'uses: actions/setup-python@v4'. Pin it to a commit SHA.

Locations:

- `action.yml:23`

### script-injection (severity: high)

Rule (a): expressions are put straight into a run: block. Offending line: 'python ${{ github.action_path }}/update-yaml.py -i ${{ inputs.infile }} -V "${{ inputs.varlist }}" > ${{ github.action_path }}/.update-yaml.tmp'. A caller can use inputs.infile or inputs.varlist to inject shell commands. Pass these values through env: variables and double-quote them when the script uses them.

Locations:

- `action.yml:25`

### script-injection (severity: high)

Rule (a): expressions are put straight into a run: block of the update-yaml step. Offending lines: 'updated=$((diff ${{ inputs.infile }} ${{ github.action_path }}/.update-yaml.tmp || true) | wc -l ...' and 'mv ${{ github.action_path }}/.update-yaml.tmp ${{ inputs.infile }}'. A caller can use inputs.infile to inject shell commands. Use env: variables and double-quote them.

Locations:

- `action.yml:28`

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
index 3bf806b..da7647c 100644
--- a/action.yml
+++ b/action.yml
@@ -20,16 +20,40 @@ outputs:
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
+        INFILE: ${{ inputs.infile }}
+        VARLIST: ${{ inputs.varlist }}
+      run: |
+        python "$ACTION_PATH/update-yaml.py" -i "$INFILE" -V "$VARLIST" > "$ACTION_PATH/.update-yaml.tmp"
       shell: bash
-    - run: >
-        updated=$((diff ${{ inputs.infile }} ${{ github.action_path }}/.update-yaml.tmp || true) | wc -l | sed -e 's/ //g') ;
-        if [ $updated = 0 ]; then updated='false' ; else updated='true' ; fi ;
-        echo "::set-output name=updated::${updated}" ;
-        mv ${{ github.action_path }}/.update-yaml.tmp ${{ inputs.infile }}
+    - env:
+        ACTION_PATH: ${{ github.action_path }}
+        INFILE: ${{ inputs.infile }}
+      run: |
+        updated=$((diff "$INFILE" "$ACTION_PATH/.update-yaml.tmp" || true) | wc -l | sed -e 's/ //g')
+        if [ "$updated" = "0" ]; then updated='false' ; else updated='true' ; fi
+        echo "updated=${updated}" >> "$GITHUB_OUTPUT"
+        mv "$ACTION_PATH/.update-yaml.tmp" "$INFILE"
       shell: bash
       id: update-yaml

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, static-inline-injection, prior-fix

**Notes:**

Pinned actions/setup-python to its v4 commit SHA (7f4fc3e…, kept a '# v4' comment). Moved the github.action_path, inputs.infile and inputs.varlist expressions into each step's env: block and put double quotes around every use. infile is one path and varlist is a single -V argument, as upstream had it, so quoting doesn't change how either is passed. Also replaced the deprecated ::set-output command with a write to $GITHUB_OUTPUT. This re-applies the previous harden's patch. No tests were run on these changes.


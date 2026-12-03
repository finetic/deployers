# Statamic Build & Push

After checkout, the build generates `security.txt` when the caller provides
a path or contact, or sets `security_txt_required` to `true`. Read Actions
variables in the calling workflow and pass them to the action:

```yaml
with:
  security_txt_path: ${{ vars.SECURITY_TXT_PATH }}
  security_txt_email: ${{ vars.SECURITY_TXT_EMAIL }}
  security_txt_phone: ${{ vars.SECURITY_TXT_PHONE }}
```

Set at least one of `SECURITY_TXT_EMAIL` and `SECURITY_TXT_PHONE` on the platform
running the workflow. The build defaults to `public/.well-known/security.txt`.
The output path is relative to the project workspace and
must point to a file included in the image and served at `/.well-known/security.txt`.
The file expires one calendar year after the build in UTC.

The reusable deployment workflows require a security contact by default. Pass
`security_txt_required: false` to generate the file only when a path or contact
variable is configured. Workflows with their own build step can call
`finetic/deployers/statamic-security-txt@main` after checkout with the same inputs.

Without `bake_file`, this action retains its existing single-image build, tags and
registry-cache behavior. `site_name` selects that image and cache name.

Set `bake_file` to a local HCL/Compose Bake definition to build multiple images in
one BuildKit graph. The default Bake group is built and pushed. The file owns its
contexts, Dockerfiles, targets, site-to-theme mapping, image names, platforms and
cache configuration. Bake receives these environment variables:

| Variable | Value |
| --- | --- |
| REGISTRY | `inputs.registry` |
| IMAGE_TAG | `inputs.image_tag` |
| GIT_REVISION | `github.sha` |
| COMPOSER_AUTH | `inputs.composer_auth`, for an env-backed BuildKit secret |

Example consumer additions:

```yaml
with:
  # Existing credentials/registry/tag inputs still apply.
  bake_file: docker/docker-bake.hcl
```

The Bake file should reference Composer auth as
`type=env,id=composer_auth,env=COMPOSER_AUTH`. Never pass credentials as build args.
`site_name` remains an input for compatibility; Bake defines its own image names.
Only enable this input in consumers after this action version has been published.

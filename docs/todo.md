# TODO

Around the format of image paths, the type is string for albums because we insert it later. This can be image but then this should be consistent in the app to always use prefix or not in the CMS and in the code.

---

Use `type: image` on the `image` field in `.pages.yml` and update your Jekyll templates or build logic to strip the `/assets/images/` prefix (or read the basename) when rendering album covers.

* **CMS workflow:** Lets editors pick and upload images through the media picker instead of typing filenames by hand.
* **Repository compatibility:** Keeps existing bare filenames in your content files working without renaming files or changing storage shapes.

```yaml
- name: image
  type: image
```

In your Jekyll layout or template where the cover is used, normalize the value by removing `/assets/images/` if present before building the final image path or URL.

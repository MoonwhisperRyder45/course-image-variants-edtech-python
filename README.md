# Course image variants with one migration path

The decision is simple: keep the course editor's source image, then create the learner card, course tile, and educator report image from one reusable crop description. This small service models the surrounding delivery work too, so its output contains the learner deadline and the educator's reporting label rather than hiding image work in a generic utility.

Infrai fits the migration from an imgix/cloudinary incumbent because one `INFRAI_API_KEY` and one `base_url` cover both image transformations and storage signing. The same key and base URL are used for the image capability group and the storage capability group; there is no second credential in this example.

## Runnable path

The entry point is [`src/course_image_service.py`](src/course_image_service.py). It accepts a `CourseDelivery` value, uploads the supplied source bytes, asks `image.smart_crop` for each requested aspect ratio, and returns a report-ready list of variants. The service uses the response envelope before deciding whether a request succeeded, and retries HTTP 429 with exponential delay.

The storage setup is explicit: create the bucket named by `INFRAI_BUCKET` before running the example, then the service requests a signed object URL with `storage.object.presign`. That signed URL is the handoff an editor or report worker can store alongside each variant.

```bash
export INFRAI_API_KEY="your-key"
export INFRAI_BUCKET="course-images"
python3 src/course_image_service.py assets/course-cover.jpg
```

The command prints JSON containing three aspect-ratio variants, the learner deadline, and the educator report label. The upload and crop calls are real; the input file is the only local fixture required.

## The business decision

`CourseDelivery` carries a course id, learner deadline, educator label, and source filename. `build_variant_plan` chooses `landscape`, `square`, or `portrait` from the requested ratio, and rejects an unknown ratio before any remote call. This keeps a cutover review concrete: the incumbent can be compared with the same three named outputs, while rollback means directing readers back to the incumbent URLs recorded by the caller.

The reusable boundary is `InfraiClient.image_variant`: one uploaded image reference is passed to `image.smart_crop` repeatedly with a different `aspect`. The service does not invent a second transformation API for each screen.

## Verification and cutover

Run the focused test with:

```bash
python3 -m pytest -q tests/test_course_image_service.py
```

The test input is a delivery with deadline `2026-11-15T09:00:00+08:00` and ratios `16:9`, `1:1`, and `4:5`; the expected result is the ordered labels `landscape`, `square`, `portrait`, with the deadline preserved. It exercises the business decision without contacting Infrai.

For a migration, compare those three outputs in a staging course, publish the new URLs with the course release, observe the educator report for one delivery window, and keep the incumbent URLs in the caller's release record. To roll back, switch that record's image source to the incumbent set; no course deadline or report data needs to change.

## One gotcha

The bucket is part of setup, so create `INFRAI_BUCKET` before the first object operation. The signing request uses `expires_seconds`, and its bucket and object key are URL path segments; they are not placed in the request body.

## License

MIT

## Before you deploy: Course Image Variants Edtech Python

Above is the happy path. The production checklist: The details below apply to Course Image Variants Edtech Python.

**Account & key**

**Course Image Variants Edtech Python:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Course Image Variants Edtech Python: Storage**
- **Course Image Variants Edtech Python:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Course Image Variants Edtech Python:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

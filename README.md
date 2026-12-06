# xmip-core-archive-google-cloud-storage

Google Cloud Storage archive target: one item is one object in a bucket,
its TOML metadata a second object under `.meta`, each created only where
none is and never written over. A technology of
[xmip-core-archive](https://github.com/xmip-io/xmip-core-archive), whose
README holds the rule every store laid out by name follows
(`archive::named`); this crate is its `Named` over one bucket, through the
google-cloud-storage transport's client.

Every object is created with `ifGenerationMatch=0`, which Cloud Storage
writes only where no object of the name exists and answers
`412 Precondition Failed` otherwise
([Request preconditions](https://docs.cloud.google.com/storage/docs/request-preconditions)).
The receipt is `google-cloud-storage://<bucket>/<object>`, as the
transport's `origin` writes it; a receipt naming another bucket is
refused.

The archive is handed what its identity's presenter says in
`Authorization`, `Bearer <token>`, and sends it as it is
(`GcsArchive::new`); obtaining the token is outside this crate, as it is
outside the transport's.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.

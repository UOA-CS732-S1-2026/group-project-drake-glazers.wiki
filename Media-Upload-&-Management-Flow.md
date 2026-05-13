### Upload Flow

    POST /api/media/upload-url
    { mediaType, fileExt }
            │
            ▼
    Validate mediaType + extension combo
    Generate path: memories/{userId}/{uuid}.{ext}
            │
            ▼
    createSignedUploadUrl()
            │
            ▼
    Return { signedUrl, token, path } to client
            │
            ▼
    Client: PUT signedUrl (file bytes) ──────────────► Supabase Storage
                                                       - Enforce 50MB limit
                                                       - Enforce MIME types
                                                            │
                                                            ▼
                                                          200 OK

---

### Attach Media to a Memory

    POST /api/memories/:memoryId/media
    { mediaPath, mediaType }
            │
            ▼
    Check memory ownership (memory.userId == req.authUserId)
            │
            ▼
    INSERT Media row { memoryId, mediaPath, mediaType }
            │
            ▼
    201 { media row }

---

### Read Media

    GET /api/memories/:memoryId/media
            │
            ▼
    Check memory ownership
    Fetch Media rows from DB
            │
            ▼
    createSignedUrls(paths, 3600s) ──► Supabase Storage
                                             │
                                             ▼
                                  [{ path, signedUrl }]
            │
            ▼
    200 [{ ...media, signedUrl }]

---

### Delete a Single Media Item

    DELETE /api/media/:id
            │
            ▼
    Check ownership via media.memory.userId
            │
            ▼
    storage.remove(path) ──► Supabase Storage (delete object)
            │
            ▼
    DELETE Media row from DB
            │
            ▼
    200 { id }

---

### Delete a Memory (Cascade)

    DELETE /api/memories/:id
            │
            ▼
    Fetch all media paths for this memory
            │
            ▼
    DELETE Memory row
    (Prisma cascade deletes all Media rows)
            │
            ▼
    storage.remove(all paths) ──► Supabase Storage (delete all objects)
            │
            ▼
    200 { memory }

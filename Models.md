### Book Search Engine Application Model

- User (referenced document)
- Book (SCHEMA ONLY - embedded document) 

**User**:

* `username`
  * String
  * Unique
  * Required

* `email`
  * String
  * Required
  * Unique
  * Must match a valid email address checked with a regex

* `password`
  * String
  * Required

* `savedBooks` 
  * Array of nested documents created with the `bookSchema`

**Schema Settings**:

- Added a virtual called `bookCount` that retrieves the length of the user's `savedBooks` array length on query.
- Added a method for `password` is hashed using `bcrypt` package. Also, the hashed `password` is compared and validated for logging in.

---

**Book** (SCHEMA ONLY)

* `authors`
  * array of String

* `bookId`
  * String
  * Required
  * Unique (saved book id from GoogleBooks API)

* `description`
  * String
  * Required

* `title`
  * String
  * Required

* `image`
  * String

* `link`
  * String

---
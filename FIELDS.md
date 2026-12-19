# Output fields of the WAUG Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `reviewId` | number | Unique review identifier. | **personal** |
| `goodsId` | number | WAUG goods identifier. | `102845` |
| `memberName` | string | Review author display name. | **personal** |
| `commentRate` | number | Review rating. | `5` |
| `commentMsg` | string | Review text. | `When you think of Singapore, you think of Universal…` |
| `commentImages` | array | Review image URLs. | **personal** |
| `regDate` | string | Review creation date. | `2026-11-30 00:00:00` |
| `modifyDate` | string | Review modification date. | `2026-11-30 21:19:00` |
| `likeCount` | number | Like count. | `0` |
| `isLiked` | boolean | Whether current user liked the review. | **personal** |
| `isWriter` | boolean | Whether current user authored the review. | **personal** |
| `replies` | array | Replies associated with the review. | **personal** |
| `replies[].reviewId` | number |  | **personal** |
| `replies[].goodsId` | number |  | **personal** |
| `replies[].memberName` | string |  | **personal** |
| `replies[].commentRate` | number |  | **personal** |
| `replies[].commentMsg` | string |  | **personal** |
| `replies[].commentImages` | array |  | **personal** |
| `replies[].regDate` | string |  | **personal** |
| `replies[].modifyDate` | string |  | **personal** |
| `replies[].parentId` | number |  | **personal** |
| `replies[].likeCount` | number |  | **personal** |
| `replies[].isLiked` | boolean |  | **personal** |
| `replies[].isWriter` | boolean |  | **personal** |
| `replies[].subject` | string |  | **personal** |
| `replies[].replies` | array |  | **personal** |

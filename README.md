# Security audit: libexpat/libexpat

Date: 2026-12-22 | Auditor: [mutsuumii](https://github.com/mutsuumii)

## Summary

Found 82 issue(s): 11 critical, 71 high.

## Findings

### 1. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/benchmark/benchmark.c` line 151

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(XMLBuf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 2. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/benchmark/benchmark.c` line 164

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(XMLBuf);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 3. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/benchmark/benchmark.c` line 117

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
XMLBuf = malloc(fileAttr.st_size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 4. [HIGH] Use-after-free pattern

**CWE-416** | `expat/xmlwf/readfilemap.c` line 136

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 5. [HIGH] Use-after-free pattern

**CWE-416** | `expat/xmlwf/readfilemap.c` line 142

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 6. [HIGH] Use-after-free pattern

**CWE-416** | `expat/xmlwf/readfilemap.c` line 147

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(p);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 7. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/xmlwf/readfilemap.c` line 127

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
p = malloc(nbytes);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 8. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 541

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(mydata);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 9. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 563

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(mydata);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 10. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 919

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(original_string);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 11. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 1242

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(expectedEncodingName);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 12. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 1277

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(encodingName);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 13. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 1449

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(literalTarget);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 14. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 1450

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(literalData);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 15. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 1651

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(expected);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 16. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/misc_tests.c` line 1694

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(expected);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 17. [HIGH] Off-by-one in buffer boundary

**CWE-193** | `expat/tests/misc_tests.c` line 436

Loop using <= instead of < on buffer size. Final iteration writes one byte past the buffer end.

```
for (size_t j = 0; j <= sizeof(output); j++) {
```

**Fix:** Use < instead of <= in boundary comparisons. Keep separate tracking variable for string length vs buffer size.
---

### 18. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/misc_tests.c` line 533

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
mydata = malloc(sizeof(DataIssue240));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 19. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/misc_tests.c` line 555

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
mydata = malloc(sizeof(DataIssue240));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 20. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/misc_tests.c` line 818

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
void *const ptr = malloc(size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 21. [CRITICAL] Format string vulnerability

**CWE-134** | `expat/gennmtab/gennmtab.c` line 113

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
printf("static const unsigned char nmstrtPages[] = {\n");
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 22. [CRITICAL] Format string vulnerability

**CWE-134** | `expat/gennmtab/gennmtab.c` line 116

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
printf("};\nstatic const unsigned char namePages[] = {\n");
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 23. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/runtests.c` line 133

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
srunner_free(sr);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 24. [CRITICAL] Format string vulnerability

**CWE-134** | `expat/tests/handlers.c` line 201

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(buffer, sizeof(buffer),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 25. [CRITICAL] Format string vulnerability

**CWE-134** | `expat/tests/handlers.c` line 206

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(buffer, sizeof(buffer),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 26. [CRITICAL] Format string vulnerability

**CWE-134** | `expat/tests/handlers.c` line 222

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(buffer, sizeof(buffer),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 27. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/utfx.c` line 279

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
uint8_t *const utf16 = malloc(pessimisticBytesNeeded);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 28. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/fifth_edition_tests.c` line 1006

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(docUtf16);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 29. [CRITICAL] Format string vulnerability

**CWE-134** | `expat/tests/chardata.c` line 89

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(buffer, sizeof(buffer),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 30. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `expat/tests/alloc_tests.c` line 2366

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcpy(big + (bigSizeBytes - strlen(after) - 1),
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 31. [HIGH] Integer overflow in size calculation

**CWE-190** | `expat/tests/alloc_tests.c` line 2173

Arithmetic in allocator argument can overflow to a small value, causing under-allocation and subsequent heap overflow.

```
long long *const ptr = expat_malloc(parser, 4 * sizeof(long long), -1);
```

**Fix:** Validate sizes before arithmetic. Use calloc(n, size) for n*size. Check: if (n > SIZE_MAX / size) abort().
---

### 32. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/alloc_tests.c` line 2374

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(big);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 33. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2143

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
void *ptr = expat_malloc(parser, 10, -1);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 34. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2148

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
assert_true(expat_realloc(parser, ptr, SIZE_MAX, -1) == NULL);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 35. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2152

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
assert_true(expat_realloc(parser, ptr, SIZE_MAX / 2, -1) == NULL);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 36. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2156

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ptr = expat_realloc(parser, ptr, 20, -1);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 37. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2173

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
long long *const ptr = expat_malloc(parser, 4 * sizeof(long long), -1);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 38. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2207

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
assert_true(expat_malloc(parser, 1000, -1) == NULL);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 39. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2214

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
void *const ptr = expat_malloc(parser, 1000, -1);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 40. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2228

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
void *const ptr = expat_malloc(parser, 1000, -1);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 41. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2234

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
assert_true(expat_malloc(parser, 1000, -1) == NULL);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 42. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2249

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
assert_true(expat_malloc(parser, 1000, -1) == NULL);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 43. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/alloc_tests.c` line 2362

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
char *const big = malloc(bigSizeBytes);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 44. [HIGH] Integer overflow in size calculation

**CWE-190** | `expat/tests/memcheck.c` line 131

Arithmetic in allocator argument can overflow to a small value, causing under-allocation and subsequent heap overflow.

```
tracking_realloc(void *ptr, size_t size) {
```

**Fix:** Validate sizes before arithmetic. Use calloc(n, size) for n*size. Check: if (n > SIZE_MAX / size) abort().
---

### 45. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/memcheck.c` line 71

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(entry);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 46. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/memcheck.c` line 122

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(entry);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 47. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/memcheck.c` line 126

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ptr);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 48. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/memcheck.c` line 139

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
/* By definition, this is equivalent to free(ptr) */
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 49. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/memcheck.c` line 140

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
tracking_free(ptr);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 50. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/memcheck.c` line 155

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(entry);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 51. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/memcheck.c` line 62

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
AllocationEntry *const entry = malloc(sizeof(AllocationEntry));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 52. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/memcheck.c` line 69

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
entry->allocation = malloc(size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 53. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/memcheck.c` line 136

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
return tracking_malloc(size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 54. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/memcheck.c` line 148

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
entry = malloc(sizeof(AllocationEntry));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 55. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/memcheck.c` line 153

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
entry->allocation = realloc(ptr, size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 56. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/memcheck.c` line 170

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
void *const reallocated = realloc(ptr, size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 57. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/entities_tests.c` line 98

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(cdataOpen);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 58. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/entities_tests.c` line 99

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(commentOpen);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 59. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/entities_tests.c` line 100

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(piOpen);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 60. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/entities_tests.c` line 116

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(xcsText);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 61. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/entities_tests.c` line 173

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(entity);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 62. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/entities_tests.c` line 226

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(ten);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 63. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/entities_tests.c` line 232

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(entityReferencingTen);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 64. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/entities_tests.c` line 137

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
ENTITY *const entity = calloc(1, sizeof(ENTITY));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 65. [HIGH] Use-after-free pattern

**CWE-416** | `expat/examples/element_declarations.c` line 81

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(stackTop);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 66. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/examples/element_declarations.c` line 68

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
Stack *const newStackTop = malloc(sizeof(Stack));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 67. [HIGH] Integer overflow in size calculation

**CWE-190** | `expat/tests/memcheck.h` line 43

Arithmetic in allocator argument can overflow to a small value, causing under-allocation and subsequent heap overflow.

```
void *tracking_realloc(void *ptr, size_t size);
```

**Fix:** Validate sizes before arithmetic. Use calloc(n, size) for n*size. Check: if (n > SIZE_MAX / size) abort().
---

### 68. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/memcheck.h` line 41

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
void *tracking_malloc(size_t size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 69. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/memcheck.h` line 43

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
void *tracking_realloc(void *ptr, size_t size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 70. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `expat/xmlwf/xmlmime.c` line 129

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcpy(charset, "us-ascii");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 71. [CRITICAL] Buffer overflow via unsafe string function

**CWE-120** | `expat/xmlwf/ct.c` line 124

strcpy/strcat/sprintf/gets without bounds checking. Stack or heap overflow leads to code execution.

```
strcpy(charset, "us-ascii");
```

**Fix:** Use strncpy, strncat, snprintf with explicit size. Null-terminate manually. Prefer strlcpy/strlcat where available.
---

### 72. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/minicheck.c` line 117

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(tc);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 73. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/minicheck.c` line 131

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(suite);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 74. [HIGH] Use-after-free pattern

**CWE-416** | `expat/tests/minicheck.c` line 283

Freed pointer not immediately set to NULL. Dangling pointer reuse corrupts heap and can lead to code execution.

```
free(runner);
```

**Fix:** Set pointer to NULL immediately after free(). Enable AddressSanitizer in CI: -fsanitize=address.
---

### 75. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/minicheck.c` line 61

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
Suite *suite = calloc(1, sizeof(Suite));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 76. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/minicheck.c` line 70

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
TCase *tc = calloc(1, sizeof(TCase));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 77. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/minicheck.c` line 101

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
tcase_test_function *const new_tests = realloc(tc->tests, new_size);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 78. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/minicheck.c` line 136

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
SRunner *const runner = calloc(1, sizeof(SRunner));
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 79. [CRITICAL] Format string vulnerability

**CWE-134** | `expat/tests/structdata.c` line 115

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(buffer, sizeof(buffer),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 80. [CRITICAL] Format string vulnerability

**CWE-134** | `expat/tests/structdata.c` line 134

User-controlled string passed as printf format argument. Attacker reads stack memory or overwrites return addresses via %n.

```
snprintf(buffer, sizeof(buffer),
```

**Fix:** Use a literal format string: printf("%s", user_input). Never pass user data as the format argument.
---

### 81. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/structdata.c` line 64

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
XML_Char *const dup = malloc(byte_count);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

### 82. [HIGH] Missing NULL check after allocation

**CWE-476** | `expat/tests/structdata.c` line 97

Return value of malloc/realloc not checked for NULL. On allocation failure the program dereferences NULL, causing a crash or exploitable condition.

```
entry->str = xmlstrdup(s);
```

**Fix:** Always check: ptr = malloc(n); if (!ptr) { handle_error(); return; }
---

# Testing Notes

I wrote unit tests in `DigitalProductTest`, `ProductServiceTest`, and `InMemoryProductRepositoryTest` to check price validation rules, boundary values, found and missing ID lookups, and save/delete behaviour so regressions are caught automatically rather than by clicking around in Swagger. In `ProductServiceTest`, `ProductRepository` is mocked with `@Mock` and injected with `@InjectMocks` so the service is tested in isolation, meaning a test failure points to a service rule or interaction issue instead of repository storage. Coverage for `ProductService` is above the 70% target and `InMemoryProductRepository` methods are exercised by tests, while remaining uncovered lines are mostly untouched branches or framework and getter/setter boilerplate.

## What I Tested and Why
- `DigitalProductTest` checks valid price updates (with a small floating-point delta) and rejects negative prices with `assertThrows`, testing around rule boundaries instead of picking safe middle numbers.

- `ProductServiceTest` uses `@ExtendWith(MockitoExtension.class)`, `when(...).thenReturn(...)`, `verify(...)`, and `verify(..., never()).delete(any())` to cover `findAll`, `findById` (both found and `ProductNotFoundException`), `addProduct`, and `deleteProduct`[cite: 3].

- `InMemoryProductRepositoryTest` creates a fresh repository in `@BeforeEach` and verifies that saving a product with a `null` ID assigns a non-null ID, missing IDs return an empty `Optional`, and deleting removes a product[cite: 3].

- Ran `./mvnw test` (or `mvnw.cmd test` on Windows) and confirmed `BUILD SUCCESS` before committing[cite: 3].
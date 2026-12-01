# C# / xUnit rules

Runner-agnostic where possible: examples use xUnit, but the same structure
applies to NUnit/MSTest. Check which assertion library and mocking library
the repo uses (e.g., xUnit `Assert`, FluentAssertions, Shouldly; NSubstitute,
Moq) and match it.

## Structure and naming
- Use one outer test class per unit (`ApplyPromoCodeTests`) and **nested
  `public class`es** per domain rule or area (`ApplyingDiscounts`,
  `NoOpsAndBoundaries`). This groups tests like `describe` blocks in Test
  Explorer / `dotnet test` and keeps rule-specific setup/mocks local.
- Name test methods `Given_<condition>_<ExpectedOutcome>`
  (`Given_expired_promo_Returns_zero_discount`). Keep names short; the nested
  class already provides the domain context.
- For `[Theory]` tests, put `string scenario` as the **first parameter** so
  every row is self-describing in test output and boundary pairs stay aligned:
  - Use `[InlineData("at exact expiry (1000)", ...)]` for primitives.
  - Use `TheoryData<string, ...>` when inputs include objects or records
    (keeping `string scenario` as column 1 ensures xUnit runners display each
    row separately).
- Location: mirror the source project in the test project (for example
  `src/Billing/PromoCalculator.cs` -> `tests/Billing.Tests/PromoCalculatorTests.cs`).

## Test data and determinism
- Build valid test objects with small `Make*` factory methods using optional
  named parameters and sensible defaults (`MakePromo(expiresAtMs: 1000)`), so
  each test only specifies the fields it depends on.
- Use fixed literals (`"user-1"`, fixed timestamps) in anything an assertion
  depends on. Never use `DateTime.Now`, `DateTime.UtcNow`, or `Random`.
- Inject `TimeProvider` (or a clock/timestamp parameter) instead of calling
  system time directly; use `FakeTimeProvider` in tests.
- `Guid.NewGuid()` is fine for throwaway IDs the test never asserts on; use
  fixed `Guid.Parse("...")` / deterministic IDs for anything asserted or
  persisted to a database.

## Mocking and fakes
- Prefer real code and lightweight in-memory fakes (implementing the
  interface) over mock setups, especially when two or more tests need the same
  collaborator behavior.
- Mock only at system boundaries (HTTP, email, queues, external SDKs). Do not
  mock your own pure helpers or value objects.
- Keep mock setup minimal and inside the test (or a small helper on the nested
  class), not a giant outer-class constructor full of unused `.Setup(...)`
  calls.
- Assert return values and state changes first. Use `Verify(...)` /
  `Received()` only when the outbound call *is* the behavior.
- Async: always `async Task` (never `async void`); use
  `await Assert.ThrowsAsync<T>(...)` for expected exceptions. Never
  `Thread.Sleep` or `Task.Delay` to wait for async work.

## C# / xUnit smells to flag
- One flat 500-line test class sharing a giant constructor of 6+ mocks.
- Positional `[InlineData(10000, true, 1001, false)]` with no `string scenario`
  label.
- `Verify(..., Times.Once)` / `Received(1)` as the only assertion on a
  calculation or query.
- Mocking a collaborator and asserting that the mock returned what you set up.
- `Task.Delay` / `Thread.Sleep`, or `DateTime.UtcNow` / `Guid.NewGuid()` in
  assertions.

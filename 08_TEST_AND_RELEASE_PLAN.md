# Test and Release Plan

## Required automated tests

- Authentication and refresh-token rotation
- Permission denial for unauthorized roles
- Cross-tenant read/write attempts
- Stock cannot become negative unless warehouse permits it
- GRN quantity cannot exceed ordered quantity
- Collection allocation cannot exceed invoice balance
- Voucher debit equals credit
- Concurrent document numbering produces no duplicates
- Rollback leaves no partial stock or accounting postings

## Release gates

1. `go test ./...`
2. `npm run build`
3. Apply migrations to a fresh database
4. Complete API smoke tests
5. Backup/restore test
6. Security dependency scan
7. User acceptance test with a distributor
8. Production deployment with rollback plan

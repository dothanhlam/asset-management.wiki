# Entities
 * Employee
 * Asset
 * Provider

# Entity Definition
 * Employees (id, firstName, lastName, title, workingEmail, email, phone, address, statusId )
 * EmployeeStatus(id, status)
 * AssetCategory (id, category)
 * AssetStatus (id, status)
 * Provider (id, provider, address, email, telephone, referenceEmployeeId)
 * Asset(id, employeeId, categoryId, statusId, Model, Serial, acquiredDate, expiredDate, soldDate, purchasedDate, purchasedPrice)
 * Depreciation(id, assetId, depreciationDate, depreciationAmount)
 * Maintenance(id, assetId, maintenanceDate, description, performedBy, cost)
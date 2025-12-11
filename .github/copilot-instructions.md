# GitHub Copilot Instructions for NetSuite Code Generation

## Purpose
This file provides context and guidelines for GitHub Copilot to optimize code generation for:
- NetSuite SuiteScript 2.x development
- PDF generation with FreeMarker templates
- Advanced PDF manipulation
- ERP automation and integration

## Repository Context

### Technologies in Use
- **Primary Language**: JavaScript (SuiteScript 2.x)
- **Framework**: NetSuite platform
- **PDF Tools**: FreeMarker (templating), Apache FOP (rendering)
- **APIs**: REST, SOAP
- **Runtime**: Node.js compatible patterns

### Project Structure
```
src/
  scripts/
    client-side/      # Form/List-level scripts
    server-side/      # Suitelet, RESTlet scripts
    scheduled/        # Scheduled scripts
    map-reduce/       # Map/Reduce scripts
    examples/         # Reference implementations
  pdf/
    generators/       # PDF creation logic
    templates/        # FreeMarker template files
    helpers/          # PDF utility functions
    examples/         # PDF workflow examples
  utils/
    api-helpers/      # NetSuite API wrappers
    data-transformers/# Data mapping utilities
    validators/       # Input validation
    logger.js         # Logging
  types/
    netsuite.d.ts     # Type definitions
```

## Coding Standards

### SuiteScript 2.x Standards
1. **Module Pattern**:
   ```javascript
   define(['N/record', 'N/search'], function(record, search) {
       function doSomething() {
           // Implementation
       }
       return {
           doSomething: doSomething
       };
   });
   ```

2. **Error Handling**: Always use try-catch and log errors
   ```javascript
   try {
       // Code
   } catch (err) {
       log.error('Error message', err.message);
       throw err;
   }
   ```

3. **Type Safety**: Use JSDoc for type documentation
   ```javascript
   /**
    * @param {number} orderId - The sales order internal ID
    * @param {Object} itemData - Item information
    * @returns {number} The created transaction ID
    */
   function createInvoice(orderId, itemData) {
       // Implementation
   }
   ```

4. **Naming Conventions**:
   - Variables: camelCase
   - Functions: camelCase
   - Classes: PascalCase
   - Constants: UPPER_SNAKE_CASE
   - NetSuite IDs: clarify with prefix (e.g., customerId, fieldId)

5. **Logging**:
   ```javascript
   log.debug('Operation started', { entityId: id, timestamp: new Date() });
   log.error('Critical failure', errorMessage);
   ```

### PDF Generation Standards

1. **FreeMarker Template Pattern**:
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <root>
       <title>${documentTitle}</title>
       <#list items as item>
           <row>
               <description>${item.name?html}</description>
               <amount>${item.amount?string["0.00"]}</amount>
           </row>
       </#list>
   </root>
   ```

2. **Data Transformation**:
   - Always escape special characters
   - Format dates consistently (ISO 8601)
   - Handle null/undefined values explicitly
   - Validate numeric formatting

3. **PDF Generation Function**:
   ```javascript
   /**
    * Generates PDF from template and data
    * @param {string} templatePath - Path to FreeMarker template
    * @param {Object} data - Data object for template
    * @returns {Buffer} PDF file buffer
    */
   function generatePDF(templatePath, data) {
       // Implementation using N/render module
   }
   ```

### Code Quality Guidelines

1. **File Size**: Keep files under 500 lines
2. **Function Length**: Keep functions under 50 lines when possible
3. **Comments**: 
   - Comment WHY, not WHAT
   - Use JSDoc for public functions
   - Explain complex business logic
4. **DRY Principle**: Reuse utility functions from utils/ folder
5. **Performance**:
   - Minimize API calls
   - Batch operations when possible
   - Use search filters to reduce result sets

## Common Patterns

### Search Pattern
```javascript
function searchRecords(type, filters, columns) {
    const searchObj = search.create({
        type: type,
        filters: filters,
        columns: columns
    });
    
    const results = [];
    searchObj.run().each(function(result) {
        results.push({
            id: result.id,
            values: result.values
        });
        return true;
    });
    
    return results;
}
```

### Record Manipulation
```javascript
function createOrUpdateRecord(type, id, fieldValues) {
    try {
        const rec = id 
            ? record.load({ type: type, id: id }) 
            : record.create({ type: type });
        
        for (const [fieldId, value] of Object.entries(fieldValues)) {
            rec.setValue({ fieldId: fieldId, value: value });
        }
        
        return rec.save({ ignoreMandatoryFields: false });
    } catch (err) {
        log.error('Record operation failed', { type, id, error: err.message });
        throw err;
    }
}
```

### PDF Template + Generator
```javascript
// In templates folder: invoice.ftl
<?xml version="1.0" encoding="UTF-8"?>
<invoice>
    <number>${invoice.id}</number>
    <date>${invoice.date}</date>
    <items>
        <#list invoice.items as item>
            <item>
                <desc>${item.description}</desc>
                <qty>${item.quantity}</qty>
                <price>${item.price?string["0.00"]}</price>
            </item>
        </#list>
    </items>
</invoice>

// In generators folder: invoicePdfGenerator.js
function generateInvoicePDF(invoiceId) {
    const invoiceData = loadInvoiceData(invoiceId);
    
    return render.xmlToPdf({
        xmlString: render.freemarkerXmlString({
            templateFile: 'templates/invoice.ftl',
            data: invoiceData
        })
    });
}
```

## When Generating Code, Consider

1. **Error Handling**: Always include try-catch blocks
2. **Logging**: Add log statements for debugging
3. **Type Safety**: Include JSDoc type definitions
4. **NetSuite APIs**: Use proper module imports
5. **Performance**: Minimize API calls and batch operations
6. **Security**: Validate and sanitize all inputs
7. **Testing**: Include test cases or test structure
8. **Documentation**: Include inline comments for complex logic

## PDF Generation Checklist

When Copilot generates PDF code:
- [ ] Separate template from logic
- [ ] Handle character encoding (UTF-8)
- [ ] Include error handling for missing data
- [ ] Format numbers and dates consistently
- [ ] Test with various data sizes
- [ ] Include XSL-FO for advanced styling if needed
- [ ] Document template variables
- [ ] Include fallback values for optional fields

## File Naming Conventions

- Client scripts: `[recordType]ClientScript.js`
- Server scripts: `[functionName]Suitelet.js`
- Scheduled scripts: `[jobName]Scheduled.js`
- Map/Reduce: `[processName]MapReduce.js`
- PDF generators: `[docType]PdfGenerator.js`
- Utilities: `[domainName]Helper.js`
- Templates: `[documentType].ftl`

## Preferred Imports for Common Modules

```javascript
define([
    'N/record',        // Record operations
    'N/search',        // Search functionality
    'N/format',        // Date/number formatting
    'N/encode',        // String encoding
    'N/render',        // PDF/XML rendering
    'N/https',         // HTTP requests
    'N/log',           // Logging
    'N/error',         // Custom errors
], function(record, search, format, encode, render, https, log, error) {
    // Implementation
});
```

## Important NetSuite Rules

1. **Governance**: Be aware of NetSuite API unit limits
2. **Script Deployment**: Always deploy scripts properly
3. **Form/List Scripts**: Cannot execute certain long-running operations
4. **Scheduled Scripts**: Best for batch operations
5. **Map/Reduce**: For processing large datasets
6. **Field IDs**: Use 'customfield_' prefix for custom fields
7. **CSV Export**: Use N/record.toJSON() for data export

## Testing Approach

- Create test files in __tests__ directories
- Use mock data that represents real scenarios
- Test edge cases (null values, empty arrays, etc.)
- Include performance benchmarks for heavy operations

---

**Last Updated**: December 2024
**For**: GitHub Copilot Code Generation

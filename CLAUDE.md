# CLAUDE.md - DTLs Repository Guide

## Repository Overview

This repository contains a collection of **Data Transformation Language (DTL)** examples for **InterSystems IRIS/Cache** healthcare integration systems. DTLs are XML-based transformations primarily used for converting HL7 messages and other healthcare data formats.

**Repository:** dsfranco-mit/DTLs
**Primary Language:** ObjectScript (embedded in XML)
**Domain:** Healthcare Integration (HL7 v2.x, X12 EDI)

## Project Structure

```
DTLs/
├── DTLExample.xml              # Example DTL transformation
├── DTLExampleExplanation.txt   # Human-readable explanation
├── DTL1.xml - DTL44.xml       # 44 DTL transformation examples
├── DTL1Explanation.txt - DTL44Explanation.txt  # Explanations for each
├── Eval_DTLs.json             # Evaluation dataset (large)
├── Eval_DTLs2.json            # Additional evaluation dataset
└── evaluation_dataset_21-40.json  # Subset evaluation dataset
```

### File Organization

1. **DTL XML Files** (45 total including DTLExample.xml)
   - XML documents containing InterSystems DTL transformations
   - Each defines a source-to-target message transformation
   - Uses ObjectScript for complex logic

2. **Explanation Files** (45 total)
   - Plain text explanations of each corresponding DTL
   - Describes business logic, data flow, and transformation rules
   - Critical for understanding intent behind transformations

3. **Evaluation Datasets** (JSON)
   - Structured as arrays of objects with:
     - `index`: DTL identifier (e.g., "DTL21")
     - `explanation`: Detailed transformation description
     - `instruction`: Natural language task description
     - `output`: Expected DTL XML code
   - Used for training/evaluating DTL generation models

## DTL Transformation Patterns

### Common Source Types
- `EnsLib.HL7.Message` - HL7 v2.x messages (most common)
- `EnsLib.EDI.XML.Document` - XML documents (HL7v3, CDA)
- `EnsLib.EDI.X12.Document` - X12 EDI messages (834, etc.)
- Custom message classes (e.g., `HEREN.PACS.MSG.*`, `BKIP.*`)

### Common Target Types
- `EnsLib.HL7.Message` - HL7 v2.x messages
- `EnsLib.HL7.Segment` - Individual HL7 segments
- Custom message classes for proprietary systems

### Transformation Elements

#### Basic Assignment
```xml
<assign value='source.{MSH:MessageControlID}' property='target.{MSH:MessageControlID}' action='set' />
```

#### Conditional Logic
```xml
<if condition='..Exists("lookup_table", source.field)'>
  <true>
    <assign value='..Lookup("lookup_table", source.field)' property='target.field' action='set' />
  </true>
  <false>
    <assign value='"default_value"' property='target.field' action='set' />
  </false>
</if>
```

#### Iteration
```xml
<foreach property='source.{PIDgrp()}' key='k1'>
  <assign value='source.{PIDgrp(k1).PID:PatientName}' property='target.{PIDgrp(k1).PID:PatientName}' action='set' />
</foreach>
```

#### ObjectScript Code Blocks
```xml
<code>
<![CDATA[
  set tSegment = source.FindSegment("PID", .nIndex, .tStatus)
  set tValue = $replace(tValue, "\\X0D\\", $c(13))
]]]]>
<![CDATA[></code>
```

#### Subtransformations
```xml
<subtransform class='HEREN.DT.Segment.MSH.MSH2BaseReq' targetObj='target' sourceObj='source.{MSH}' />
```

## Key Conventions

### 1. HL7 Message Path Syntax
- **Segments:** `{MSH}`, `{PID}`, `{EVN}`
- **Fields:** `{MSH:MessageControlID}`, `{PID:PatientName}`
- **Components:** `{PID:PatientName.familyname.surname}`
- **Repeating fields:** `{PID:PatientIdentifierList()}`
- **Indexed access:** `{PID:PatientIdentifierList(1)}`
- **Groups:** `{PIDgrp()}`, `{PIDgrp(1).PID}`
- **Nested groups:** `{PIDgrpgrp().PIDgrp.PID}`

### 2. Common ObjectScript Functions
- `##class(ClassName).MethodName()` - Static method calls
- `$case(value, "A":"1", "B":"2", :"default")` - Case statement
- `$replace(string, find, replace)` - String replacement
- `$c(13)` - Character code (e.g., carriage return)
- `$zdt($h, 3)` - Date/time formatting
- `$System.Util.CreateGUID()` - Generate GUID
- `..Exists("table", key)` - Check lookup table
- `..Lookup("table", key)` - Retrieve from lookup table

### 3. Lookup Tables
- Used for code translation/mapping
- Chinese table names common (e.g., "性别转换V2", "就诊类别代码")
- Pattern: Check existence first, then lookup, provide default fallback

### 4. Data Sanitization Patterns
Common escape sequence handling:
```objectscript
set tValue = $replace(tValue, "\\X0D\\", $c(13))  // Carriage return
set tValue = $replace(tValue, "\\X0A\\", $c(10))  // Line feed
set tValue = $replace(tValue, "^", "")            // Remove component separator
```

### 5. Document Type Naming
- Standard: `2.4:ADT_A01`, `2.5.1:PMU_B01`
- Custom schemas: `EPICSuper:ADT_A11`, `PHILIPSPACS:ADT_A11`
- Vendor-specific: `ONBASE:ORU_R01`, `SWISSLOG:RDE_O11`

## Development Workflows

### Working with DTL Files

#### Reading DTL Files
1. **Always read the explanation file first** (`DTL##Explanation.txt`)
   - Provides business context and transformation intent
   - Describes conditional logic and special handling
   - May note potential errors or ambiguities

2. **Then examine the XML file** (`DTL##.xml`)
   - Verify implementation matches explanation
   - Check for edge cases and error handling
   - Look for hardcoded values that may need updating

#### Creating New DTLs
1. Start with the natural language instruction
2. Identify source and target message types
3. Map required fields and transformations
4. Add conditional logic and lookup tables as needed
5. Include data sanitization for text fields
6. Test with sample messages

#### Modifying Existing DTLs
1. Read explanation to understand intent
2. Check if change aligns with business requirements
3. Update both XML and explanation files
4. Maintain consistent formatting and annotations
5. Test thoroughly with edge cases

### Working with Evaluation Datasets

#### JSON Structure
Each entry contains:
- `index`: Unique identifier (e.g., "DTL21")
- `explanation`: Detailed transformation description
- `instruction`: Natural language task specification
- `output`: Expected XML DTL code (as escaped string)

#### Common Use Cases
1. **Training models** - Use instruction + output pairs
2. **Evaluation** - Compare generated vs. expected output
3. **Documentation** - Reference for understanding patterns
4. **Testing** - Validate DTL generation accuracy

### Git Workflow

#### Branch Naming
- Feature branches: `claude/claude-md-mkpxcu3atb2tnhmq-<session-id>`
- Must start with `claude/` for CI/CD compatibility

#### Commit Messages
- Be descriptive and reference DTL numbers when applicable
- Examples:
  - `Add DTL45 for ADT_A08 to custom patient update`
  - `Fix lookup table reference in DTL23 explanation`
  - `Update evaluation dataset with DTL21-25`

#### Push Protocol
```bash
git push -u origin <branch-name>
```
- Retry up to 4 times with exponential backoff on network errors
- Branch must match naming convention or push will fail (403)

## AI Assistant Guidelines

### Understanding Context
1. **Healthcare domain knowledge required**
   - HL7 v2.x message structure (MSH, PID, PV1, OBR, OBX, etc.)
   - Standard terminology (ADT = Admission/Discharge/Transfer, ORU = Observation Result)
   - HIPAA compliance considerations

2. **InterSystems platform specifics**
   - ObjectScript syntax and idioms
   - DTL transformation engine behavior
   - Message routing and error handling

### Code Analysis Best Practices

#### When Analyzing DTL Transformations
1. **Trace data flow** from source to target
2. **Identify business rules** in conditional logic
3. **Note hardcoded values** - may be configuration-dependent
4. **Check for data loss** - fields mapped but not used
5. **Verify error handling** - missing segments, null values
6. **Look for security issues** - SQL injection in dynamic queries, sensitive data exposure

#### Common Issues to Watch For
1. **Incorrect conditional logic**
   - Example: `condition='source.field'` when should be `condition='source.field &apos;= ""'`

2. **Redundant assignments**
   - Setting same property twice (last wins)

3. **Missing escape handling**
   - HL7 escape sequences not decoded

4. **Lookup table errors**
   - Table doesn't exist, key not found, no default

5. **Type mismatches**
   - String to number conversions without validation

### Code Generation Guidelines

#### When Creating DTL Code
1. **Follow exact XML structure** from examples
2. **Use proper CDATA escaping** for ObjectScript blocks
3. **Include annotations** to group related mappings
4. **Provide sensible defaults** for conditional logic
5. **Escape special characters** properly:
   - `&` → `&amp;`
   - `<` → `&lt;`
   - `>` → `&gt;`
   - `'` → `&apos;` (in attributes)

#### XML Formatting Standards
```xml
<transform sourceClass='...' targetClass='...' sourceDocType='...' targetDocType='...' create='new' language='objectscript' >
<group expanded='false' >
<annotation>*** SEGMENT_NAME ***</annotation>
<!-- assignments here -->
</group>
<!-- more groups -->
</transform>
```

### Question Answering

#### When Asked About DTLs
1. Reference specific file locations (e.g., "DTL24.xml:23")
2. Quote relevant sections from explanations
3. Provide context about HL7 standards if needed
4. Suggest testing approaches
5. Note any ambiguities or potential issues

#### When Asked to Modify/Create
1. Confirm understanding of requirements
2. Ask about target schema if not standard HL7
3. Clarify lookup table availability
4. Discuss error handling strategy
5. Provide both XML and explanation

## Common HL7 Segments Reference

### Administrative Segments
- **MSH** - Message Header (required in all messages)
- **EVN** - Event Type
- **PID** - Patient Identification
- **PV1** - Patient Visit
- **PV2** - Patient Visit - Additional Info
- **NK1** - Next of Kin/Associated Parties

### Order Segments
- **ORC** - Common Order
- **OBR** - Observation Request
- **OBX** - Observation/Result
- **NTE** - Notes and Comments

### Other Common Segments
- **DG1** - Diagnosis
- **AL1** - Allergy Information
- **PR1** - Procedures
- **GT1** - Guarantor
- **IN1** - Insurance

### Custom Segments (Vendor-Specific)
- **ZRX** - Custom segment (varies by implementation)
- **Z** prefix indicates custom/non-standard segment

## Resources

### InterSystems Documentation
- DTL Reference: InterSystems IRIS documentation
- ObjectScript Reference: Language syntax and functions
- HL7 Implementation Guide: Message structure and encoding

### HL7 Standards
- HL7 v2.4, 2.5, 2.5.1, 2.6 specifications
- Consult standard for segment definitions and field meanings

### This Repository
- Evaluation datasets for training examples
- Explanation files for business context
- 45 real-world transformation examples

## Troubleshooting

### Common Errors

1. **Path Not Found**
   - Check segment/field exists in message schema
   - Verify group nesting level
   - Confirm repeating field syntax `()`

2. **Transformation Fails**
   - Check for null/missing source values
   - Verify ObjectScript syntax in `<code>` blocks
   - Test lookup table existence

3. **Data Corruption**
   - Verify escape sequence handling
   - Check character encoding (UTF-8)
   - Validate HL7 delimiters not in data

4. **Performance Issues**
   - Minimize ObjectScript code blocks
   - Use direct assignments when possible
   - Avoid nested loops over large datasets

## Best Practices Summary

### For AI Assistants
1. Read explanation files before analyzing DTL code
2. Understand HL7 message structure and healthcare context
3. Validate transformation logic for data integrity
4. Check for security vulnerabilities
5. Provide clear, detailed explanations with file references
6. Test recommendations when possible
7. Note ambiguities and potential issues
8. Respect healthcare data privacy (HIPAA)

### For DTL Development
1. Use annotations to organize transformation sections
2. Implement proper error handling and defaults
3. Document business rules in comments
4. Sanitize data (escape sequences, special characters)
5. Use lookup tables for code translations
6. Keep transformations maintainable and readable
7. Test with real message samples
8. Update both XML and explanation files together

---

**Last Updated:** 2026-01-22
**DTL Count:** 45 transformations (DTLExample + DTL1-44)
**Evaluation Records:** 3 JSON files covering various DTL patterns

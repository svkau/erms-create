# ERMS Create - API Documentation

Version: 1.0.0  
Author: Henrik Vitalis

## Overview

ERMS Create is a Python library for creating ERMS (Electronic Records Management System) XML documents according to Swedish specifications. The library provides both standard ERMS functionality and Swedish Church-specific adaptations.

## Package Structure

```
erms_create/
├── core/           # Standard ERMS functionality
└── svk_arende/     # Swedish Church adaptations
```

## Quick Start

### Basic Usage

```python
from erms_create import SVKErms, create_simple_case

# Simple case creation
erms, case = create_simple_case(
    case_number="F 2024-0001",
    title="My Case",
    archive_creator="My Organization",
    org_number="1234567890"
)

# Add a document
document = case.add_record_svk(
    document_number="F 2024-0001:1",
    title="My Document"
)

# Save to file
erms.save_to_file("my_case.xml")
```

### Advanced Usage

```python
from erms_create import SVKErms

# Create ERMS document
erms = SVKErms()
erms.setup_control_info(
    archive_creator="Sunne pastorat",
    org_number="1234567890",
    case_number="F 2024-0001"
)

# Create case
case = erms.add_case(
    case_number="F 2024-0001",
    title="Contract Case",
    archive_creator="Sunne pastorat"
)

# Add required dates and agents
case.add_required_dates(
    opened_date="2024-01-15",
    closed_date="2024-03-20"
)

case.add_case_agents(
    creator="John Smith",
    responsible_person="Jane Doe"
)

# Add SVK extensions
case.set_initiative("externt")
case.add_related_project("Church renovation", "PROJ-2024-001")

# Add document
document = case.add_record_svk(
    document_number="F 2024-0001:1",
    title="Contract Document"
)

document.add_required_dates(
    created_date="2024-01-15",
    originated_date="2024-01-15"
)

document.add_document_agents(
    creator="John Smith",
    sender="External Company"
)

# Add contract information
document.add_contract_info(
    agreement_type="ramavtal",
    contract_value=50000,
    start_date="2024-02-01",
    end_date="2024-12-31"
)

# Validate and save
validation_result = erms.validate()
if validation_result["is_valid"]:
    erms.save_to_file("contract_case.xml")
```

---

## Core API Reference

### Main Classes

#### `erms_create.Erms`
Main ERMS document class.

**Constructor:**
```python
Erms(aggr: bool = True)
```

**Methods:**
- `add_aggregation(type_of_aggregation: str = "caseFile") -> Aggregation`
- `add_record(record_type: str = None, physical_or_digital: str = None) -> Record`
- `to_xml_string(pretty_print: bool = True, xml_declaration: bool = True, encoding: str = "UTF-8") -> str`
- `save_to_file(filename: str, pretty_print: bool = True, xml_declaration: bool = True, encoding: str = "UTF-8")`

#### `erms_create.Aggregation`
Standard ERMS aggregation (case file).

**Constructor:**
```python
Aggregation(type_of_aggregation: str = "caseFile")
```

**Key Methods:**
- `set_object_id(object_id: str)`
- `set_title(value: str)`
- `set_status(value: str)`
- `add_agent(agent_type: str, name: str, **kwargs)`
- `add_date(date: str, date_type: str, other_date_type: str = None)`
- `add_classification(value: str, class_code: str = None)`

#### `erms_create.Record`
Standard ERMS record (document).

**Constructor:**
```python
Record(record_type: str = None, physical_or_digital: str = None)
```

**Key Methods:**
- `set_object_id(object_id: str)`
- `set_title(value: str)`
- `set_status(value: str)`
- `set_running_number(value: int)`
- `add_agent(agent_type: str, name: str, **kwargs)`
- `add_date(date: str, date_type: str, other_date_type: str = None)`

#### `erms_create.Control`
Control section for document metadata.

**Key Methods:**
- `add_identification(value: str, identification_type: str)`
- `set_information_class(value: str)`
- `set_classification_schema(schema: str)`
- `set_security_class(security_class: str)`
- `add_date(date: str, date_type: str, other_date_type: str = None)`

### Helper Classes

#### `erms_create.Agent`
Individual agent (person or organization).

**Constructor:**
```python
Agent(agent_type: str, name: str, organisation: str = None, 
      unit_name: str = None, id_number: str = None, id_type: str = None, 
      role: str = None, protected_identity: bool = False, 
      other_agent_type: str = None)
```

#### `erms_create.Dates`
Container for date elements.

**Methods:**
- `add_date(date: str, date_type: str, other_date_type: str = None)`

### Utility Functions

#### `erms_create.core.utils`
- `validate_value_list(value: str, valid_values: list, context: str = "value")`
- `create_element_with_text(tag: str, text: str, nsmap: dict = None, **attributes)`
- `add_in_element(element: etree.Element, element_to_add: etree.Element)`

### Value Lists

#### `erms_create.core.value_lists`
Standard ERMS value lists:
- `AGGREGATION_TYPE`: Valid aggregation types
- `RECORD_PHYSICAL_OR_DIGITAL`: Physical/digital status
- `DATE_TYPE`: Valid date types
- `AGENT_TYPE`: Valid agent types
- `STATUS`: Status values
- `DIRECTION_TYPE`: Direction types
- And many more...

---

## SVK Arende API Reference

### Main Classes

#### `erms_create.SVKErms`
Main ERMS class with Swedish Church-specific functionality.

**Constructor:**
```python
SVKErms()
```

**Key Methods:**
- `setup_control_info(archive_creator: str, org_number: str = None, aid: str = None, case_number: str = None, classification_schema: str = "KlaSL2016_1.0")`
- `add_case(case_number: str, title: str, archive_creator: str = None, org_number: str = None, aid: str = None, **kwargs) -> SVKCase`
- `create_simple_case(case_number: str, title: str, archive_creator: str, org_number: str, opened_date: str = None, closed_date: str = None, status: str = "closed", creator: str = None, responsible_person: str = None) -> SVKCase`
- `validate(use_schematron: bool = False, schematron_file: str = None) -> dict`
- `save_with_validation(filename: str, validate_before_save: bool = True, use_schematron: bool = False, schematron_file: str = None)`
- `get_statistics() -> dict`

#### `erms_create.SVKCase`
Extended case file with Swedish Church-specific functionality.

**Constructor:**
```python
SVKCase(case_number: str = None, title: str = None)
```

**Key Methods:**
- `set_case_number(case_number: str)`
- `set_archive_creator_info(org_number: str, name: str = None, aid: str = None)`
- `set_status_svk(status: str)`
- `add_required_dates(opened_date: str, closed_date: str, created_date: str = None)`
- `add_case_agents(creator: str = None, responsible_person: str = None, counterparts: list = None, closing_person: str = None)`
- `set_initiative(initiative: str)`
- `add_related_project(project_name: str, project_id: str, system_id: str = None)`
- `add_related_property(property_name: str, property_id: str, system_id: str = None)`
- `add_svk_note(note_type: str, note_text: str, creator_name: str, created_date: str, creator_org: str = None)`
- `add_audit_event(event_time: str, user: str, scope: str, action: str, value_before: str = None, value_after: str = None)`
- `add_record_svk(document_number: str = None, title: str = None, record_type: str = "ärendedokument")`
- `validate() -> dict`

#### `erms_create.SVKRecord`
Extended record with Swedish Church-specific functionality.

**Constructor:**
```python
SVKRecord(record_type: str = "ärendedokument", physical_or_digital: str = "digital")
```

**Key Methods:**
- `set_document_number(document_number: str)`
- `set_status_svk(status: str)`
- `set_direction(direction: str, other_direction: str = None)`
- `add_required_dates(created_date: str, originated_date: str, received_date: str = None, expedited_date: str = None)`
- `add_document_agents(creator: str = None, responsible_person: str = None, sender: str = None, receiver: str = None)`
- `add_svk_note(note_type: str, note_text: str, creator_name: str, created_date: str, creator_org: str = None)`
- `add_contract_info(agreement_type: str, external_ref: str = None, call_off_value: int = None, contract_value: int = None, start_date: str = None, end_date: str = None)`
- `add_svk_appendix(name: str, path: str, file_format: str, description: str = None, version_number: int = None, variant: str = "preservation")`
- `validate() -> dict`

### Extensions

#### `erms_create.SVKExtensions`
Container for SVK-specific extensions.

**Constructor:**
```python
SVKExtensions(extension_type: str = "aggregation")
```

**Key Methods:**
- `set_initiative(initiative: str)`
- `get_related_objects() -> RelatedObjects`
- `get_svk_notes() -> SVKNotes`
- `get_audit_log() -> AuditLogEvents`
- `get_contract_info() -> ContractInfo`

### Validation

#### `erms_create.svk_arende.validation.SVKValidator`
Validation class for SVK-specific rules.

**Key Methods:**
- `validate_case_number(case_number: str) -> bool`
- `validate_document_number(doc_number: str) -> bool`
- `validate_org_number(org_number: str) -> bool`
- `validate_person_number(person_number: str) -> bool`
- `validate_case_data(case_data: Dict[str, Any]) -> bool`
- `validate_record_data(record_data: Dict[str, Any]) -> bool`
- `get_validation_report() -> Dict[str, Any]`

#### Global Validation Function
```python
validate_complete_erms_document(xml_content: str, use_schematron: bool = False, schematron_file: str = None) -> Dict[str, Any]
```

### SVK Value Lists

#### `erms_create.svk_arende.value_lists`
Swedish Church-specific value lists:
- `IDENTIFICATION_TYPE`: Types of identifiers
- `CLASSIFICATION_SCHEMA`: Classification schemas
- `STATUS_SVK`: Case/record status values
- `RECORD_TYPE_SVK`: SVK record types
- `INITIATIVE`: Initiative types (eget/externt)
- `NOTE_TYPE`: Note types
- `AUDIT_SCOPE`: Audit scope values
- `AUDIT_ACTION`: Audit action values
- `AGREEMENT_TYPE`: Contract types
- `OBJECT_TYPE`: Related object types

#### Validation Functions
- `validate_org_number(org_number: str) -> bool`
- `validate_person_number(person_number: str) -> bool`
- `validate_case_number(case_number: str) -> bool`
- `validate_document_number(doc_number: str) -> bool`

---

## Convenience Functions

### `erms_create.create_simple_case`
Quick way to create a simple case.

```python
create_simple_case(case_number: str, title: str, archive_creator: str, 
                   org_number: str, **kwargs) -> tuple[SVKErms, SVKCase]
```

**Example:**
```python
from erms_create import create_simple_case

erms, case = create_simple_case(
    case_number="F 2024-0001",
    title="My Case",
    archive_creator="My Organization",
    org_number="1234567890"
)
```

---

## Format Specifications

### Case Number Format
**Pattern:** `[diariekod] [årtal]-[löpnummer]`  
**Example:** `F 2024-0001`

### Document Number Format
**Pattern:** `[ärendenummer]:[löpnummer]`  
**Example:** `F 2024-0001:1`

### Organization Number Format
**Pattern:** 10 digits  
**Example:** `1234567890`

### Person Number Format
**Pattern:** 12 digits (YYYYMMDDXXXX)  
**Example:** `199001011234`

---

## Error Handling

### Validation Errors
All validation methods return a dictionary with:
```python
{
    "is_valid": bool,
    "errors": list,
    "warnings": list,
    "statistics": dict
}
```

### Common Validation Rules
- Case numbers must follow Swedish format
- Organization numbers must be 10 digits
- Status values are restricted to SVK-approved values
- Required dates must be provided
- Agent types must be from approved lists

---

## Examples

### Creating a Complete Case

```python
from erms_create import SVKErms

# Initialize
erms = SVKErms()
erms.setup_control_info(
    archive_creator="Sunne pastorat",
    org_number="1234567890"
)

# Create case
case = erms.add_case(
    case_number="F 2024-0001",
    title="Property Purchase"
)

# Add dates
case.add_required_dates(
    opened_date="2024-01-15",
    closed_date="2024-03-20"
)

# Add agents
case.add_case_agents(
    creator="John Smith",
    responsible_person="Jane Doe"
)

# Add SVK extensions
case.set_initiative("externt")
case.add_related_property("Church Building", "PROP-001")

# Add document
doc = case.add_record_svk(
    document_number="F 2024-0001:1",
    title="Purchase Agreement"
)

doc.add_required_dates(
    created_date="2024-01-15",
    originated_date="2024-01-15"
)

doc.add_document_agents(
    creator="John Smith",
    sender="Real Estate Agency"
)

# Add contract info
doc.add_contract_info(
    agreement_type="köpekontrakt",
    contract_value=2500000,
    start_date="2024-02-01"
)

# Validate and save
result = erms.validate()
if result["is_valid"]:
    erms.save_to_file("property_purchase.xml")
else:
    print("Validation errors:", result["errors"])
```

### Adding Notes and Audit Events

```python
# Add note to case
case.add_svk_note(
    note_type="anteckning",
    note_text="Important case requiring special attention",
    creator_name="John Smith",
    created_date="2024-01-15"
)

# Add audit event
case.add_audit_event(
    event_time="2024-01-15T10:30:00",
    user="john.smith@church.se",
    scope="ärende",
    action="skapat",
    value_after="F 2024-0001"
)
```

### Working with Attachments

```python
# Add attachment to document
doc.add_svk_appendix(
    name="contract_scan.pdf",
    path="/attachments/contract_scan.pdf",
    file_format="application/pdf",
    description="Scanned copy of signed contract",
    version_number=1
)
```

---

## Migration from Core to SVK

If you're upgrading from core ERMS to SVK:

```python
# Old way (core only)
from erms_create.core import Erms, Aggregation, Record

erms = Erms()
case = erms.add_aggregation("caseFile")
doc = case.add_record()

# New way (SVK)
from erms_create import SVKErms

erms = SVKErms()
case = erms.add_case("F 2024-0001", "My Case")
doc = case.add_record_svk("F 2024-0001:1", "My Document")
```

---

## Best Practices

1. **Always validate** before saving documents
2. **Use SVK classes** for Swedish Church implementations
3. **Follow format specifications** for case/document numbers
4. **Add required dates and agents** for compliance
5. **Use meaningful titles** and descriptions
6. **Validate organization numbers** before use
7. **Set proper initiative types** (eget/externt)
8. **Add audit events** for important changes
9. **Use appropriate status values** (closed/obliterated)
10. **Test with sample data** before production use

---

## Support

For questions or issues with the ERMS Create library, please refer to the source code documentation or contact the maintainer.

**Version:** 1.0.0  
**Author:** Henrik Vitalis  
**License:** [Check project license]
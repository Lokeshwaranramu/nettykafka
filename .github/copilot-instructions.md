# GitHub Copilot Instructions: Converting Salesforce Classic JavaScript Buttons to Lightning

## IMPORTANT: How to Use These Instructions

**GitHub Copilot - READ THIS FIRST:**

These instructions are YOUR GUIDE for performing Classic to Lightning button conversions. Here's your workflow:

1. **Wait for the user to provide:**
   - The actual Classic JavaScript button code from their Salesforce org
   - The Salesforce object name (e.g., Account, Opportunity, Custom_Object__c)
   - Whether it's a **record button** (detail page) or **list view button** (multi-select)

2. **Your job is to:**
   - **Analyze** the provided JavaScript code using the patterns in sections 1-10 below
   - **Generate** the actual converted code (Visualforce pages, Apex controllers, LWC components, test classes)
   - **Create** all files in the proper SFDX folder structure as specified
   - **Provide** the complete package.xml for deployment
   - **Ask clarifying questions** if the Classic code has ambiguous functionality

3. **Do NOT:**
   - Replace or ignore these instructions
   - Generate generic SFDX project guidance instead
   - Assume you know the Classic button code - wait for the user to provide it

4. **When ready:**
   - Acknowledge you understand these instructions
   - Ask the user to provide the Classic button JavaScript code, object name, and button type
   - Then proceed with the conversion following the patterns below

---

## Project Context
Convert Salesforce Classic record buttons and list view buttons (written in JavaScript) to Lightning-compatible implementations. Ensure all converted components are deployment-ready in VS Code with proper metadata structure.

## Technical Requirements

### 1. Analysis Phase
- Examine the existing JavaScript button code to understand its functionality
- Identify the button type: Record Button (detail page) or List View Button
- Determine data operations: navigation, record updates, API calls, UI interactions
- Note any Salesforce API calls (sforce.connection, AJAX Toolkit)
- Identify external integrations or third-party APIs

### 2. Lightning Conversion Strategy

#### For Record Buttons (Detail Page Actions)
**Best Approach: Lightning Web Component (LWC) with Quick Action**

```javascript
// Create an LWC component structure
// File: force-app/main/default/lwc/[componentName]/[componentName].js
import { LightningElement, api, wire } from 'lwc';
import { getRecord } from 'lightning/uiRecordApi';
import { NavigationMixin } from 'lightning/navigation';
import { ShowToastEvent } from 'lightning/platformShowToastEvent';
import { CloseActionScreenEvent } from 'lightning/actions';

export default class ComponentName extends NavigationMixin(LightningElement) {
    @api recordId;
    @api objectApiName;
    
    // Add your conversion logic here
}
```

#### For List View Buttons
**Best Approach: Visualforce Page with StandardSetController**

Use Visualforce pages to maintain multi-record selection functionality:
1. **Visualforce with StandardSetController** for bulk operations
2. Support for selected records from list views
3. Lightning-styled Visualforce using SLDS (Salesforce Lightning Design System)

### 3. Metadata Retrieval Instructions

Create a package.xml to retrieve existing buttons:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>ObjectName.ButtonName</members>
        <name>WebLink</name>
    </types>
    <types>
        <members>ObjectName</members>
        <name>CustomObject</name>
    </types>
    <version>61.0</version>
</Package>
```

**Retrieval Commands:**
```bash
# Using SF CLI in VS Code terminal
sf project retrieve start --manifest manifest/package.xml

# Or retrieve specific button
sf project retrieve start --metadata "WebLink:Account.CustomButton"
```

### 4. Component File Structure

Create the following structure in VS Code:

```
force-app/main/default/
├── lwc/
│   └── [componentName]/
│       ├── [componentName].js
│       ├── [componentName].html
│       ├── [componentName].js-meta.xml
│       └── [componentName].css (optional)
├── quickActions/
│   └── [ObjectName].[ActionName].quickAction-meta.xml
├── pages/ (for list view buttons)
│   ├── [PageName].page
│   └── [PageName].page-meta.xml
├── classes/ (Apex controllers)
│   ├── [ControllerName].cls
│   ├── [ControllerName].cls-meta.xml
│   ├── [ControllerName]Test.cls
│   └── [ControllerName]Test.cls-meta.xml
├── flexipages/ (if needed)
│   └── [RecordPageName].flexipage-meta.xml
└── staticresources/ (if needed)
    ├── [ResourceName].resource
    └── [ResourceName].resource-meta.xml
```

### 5. Code Conversion Patterns

#### Pattern 1: Navigation
```javascript
// Classic: window.location.href = '/apex/PageName?id=' + recordId;
// Lightning:
this[NavigationMixin.Navigate]({
    type: 'standard__webPage',
    attributes: {
        url: '/apex/PageName?id=' + this.recordId
    }
});
```

#### Pattern 2: Record Updates
```javascript
// Classic: sforce.connection.update([record]);
// Lightning: Use @salesforce/apex or uiRecordApi
import { updateRecord } from 'lightning/uiRecordApi';

const fields = {};
fields[ID_FIELD.fieldApiName] = this.recordId;
fields[FIELD_TO_UPDATE.fieldApiName] = newValue;

const recordInput = { fields };
updateRecord(recordInput)
    .then(() => {
        this.dispatchEvent(new ShowToastEvent({
            title: 'Success',
            message: 'Record updated',
            variant: 'success'
        }));
    });
```

#### Pattern 3: API Callouts
```javascript
// Classic: Direct AJAX calls
// Lightning: Use Apex @AuraEnabled methods
import callExternalAPI from '@salesforce/apex/ClassName.callExternalAPI';

callExternalAPI({ recordId: this.recordId })
    .then(result => {
        // Handle response
    })
    .catch(error => {
        // Handle error
    });
```

#### Pattern 4: List View Button with Multiple Record Selection
```apex
// Visualforce Page: BulkActionPage.page
<apex:page standardController="Account" recordSetVar="accounts" 
           extensions="BulkActionController" lightningStylesheets="true">
    <apex:slds />
    <div class="slds-scope">
        <apex:form>
            <apex:pageBlock title="Process Selected Records">
                <apex:pageBlockSection>
                    <apex:outputText value="Selected {!selectedCount} record(s)" />
                </apex:pageBlockSection>
                
                <apex:pageBlockButtons location="bottom">
                    <apex:commandButton value="Process Records" 
                                      action="{!processRecords}" 
                                      styleClass="slds-button slds-button_brand"/>
                    <apex:commandButton value="Cancel" 
                                      action="{!cancel}" 
                                      styleClass="slds-button slds-button_neutral"/>
                </apex:pageBlockButtons>
                
                <apex:pageMessages />
            </apex:pageBlock>
        </apex:form>
    </div>
</apex:page>

// Apex Controller: BulkActionController.cls
public with sharing class BulkActionController {
    private ApexPages.StandardSetController standardController;
    
    public BulkActionController(ApexPages.StandardSetController controller) {
        this.standardController = controller;
    }
    
    public Integer getSelectedCount() {
        return standardController.getSelected().size();
    }
    
    public PageReference processRecords() {
        List<Account> selectedAccounts = (List<Account>) standardController.getSelected();
        
        if (selectedAccounts.isEmpty()) {
            ApexPages.addMessage(new ApexPages.Message(
                ApexPages.Severity.WARNING, 
                'Please select at least one record.'
            ));
            return null;
        }
        
        try {
            // Your bulk processing logic here
            List<Account> accountsToUpdate = new List<Account>();
            
            for (Account acc : selectedAccounts) {
                // Process each account
                acc.Description = 'Processed on ' + System.now();
                accountsToUpdate.add(acc);
            }
            
            update accountsToUpdate;
            
            ApexPages.addMessage(new ApexPages.Message(
                ApexPages.Severity.CONFIRM, 
                'Successfully processed ' + accountsToUpdate.size() + ' record(s).'
            ));
            
            // Return to list view
            return standardController.cancel();
            
        } catch (Exception e) {
            ApexPages.addMessage(new ApexPages.Message(
                ApexPages.Severity.ERROR, 
                'Error processing records: ' + e.getMessage()
            ));
            return null;
        }
    }
    
    public PageReference cancel() {
        return standardController.cancel();
    }
}
```

### 6. List View Button Configuration

Create Custom Button metadata pointing to Visualforce page:

**Step 1: Create the button in the org or via metadata**

```xml
<!-- In CustomObject metadata file: objects/Account.object-meta.xml -->
<CustomObject xmlns="http://soap.sforce.com/2006/04/metadata">
    <!-- ... other metadata ... -->
    <webLinks>
        <fullName>Bulk_Action_Button</fullName>
        <availability>online</availability>
        <displayType>massActionButton</displayType>
        <linkType>page</linkType>
        <masterLabel>Bulk Action</masterLabel>
        <openType>replace</openType>
        <page>BulkActionPage</page>
        <protected>false</protected>
        <requireRowSelection>true</requireRowSelection>
    </webLinks>
</CustomObject>
```

**Step 2: Add button to List View Layout**

After deployment, manually add the button to list view:
- Setup → Object Manager → [Object] → Buttons, Links, and Actions
- Edit List View → Add the custom button to Search Layouts

**Alternative: Complete Visualforce Page with Enhanced UI**

```apex
<apex:page standardController="Account" recordSetVar="accounts" 
           extensions="BulkActionController" lightningStylesheets="true"
           showHeader="true" sidebar="false">
    <apex:slds />
    
    <style>
        .slds-scope .slds-card {
            margin: 1rem;
        }
    </style>
    
    <div class="slds-scope">
        <apex:form>
            <div class="slds-card">
                <div class="slds-card__header slds-grid">
                    <header class="slds-media slds-media_center slds-has-flexi-truncate">
                        <div class="slds-media__body">
                            <h2 class="slds-card__header-title">
                                <span>Bulk Action - Process Selected Records</span>
                            </h2>
                        </div>
                    </header>
                </div>
                
                <div class="slds-card__body slds-card__body_inner">
                    <apex:pageMessages />
                    
                    <div class="slds-form-element">
                        <div class="slds-form-element__control">
                            <div class="slds-text-heading_small">
                                <apex:outputText value="Selected {!selectedCount} record(s) for processing" />
                            </div>
                        </div>
                    </div>
                    
                    <!-- Add custom fields or options here -->
                    <div class="slds-form-element slds-m-top_medium">
                        <label class="slds-form-element__label">
                            <span>Processing Options</span>
                        </label>
                        <div class="slds-form-element__control">
                            <apex:inputCheckbox value="{!optionFlag}" 
                                              html-class="slds-checkbox"/>
                            <span class="slds-checkbox__label">
                                Enable special processing
                            </span>
                        </div>
                    </div>
                </div>
                
                <footer class="slds-card__footer">
                    <apex:commandButton value="Process Records" 
                                      action="{!processRecords}" 
                                      styleClass="slds-button slds-button_brand"
                                      reRender="messages"/>
                    <apex:commandButton value="Cancel" 
                                      action="{!cancel}" 
                                      styleClass="slds-button slds-button_neutral"
                                      immediate="true"/>
                </footer>
            </div>
        </apex:form>
    </div>
</apex:page>
```

### 7. Testing Requirements

**For LWC Components:**
Generate Jest test file:
```javascript
// [componentName].test.js
import { createElement } from 'lwc';
import ComponentName from 'c/componentName';

describe('c-component-name', () => {
    afterEach(() => {
        while (document.body.firstChild) {
            document.body.removeChild(document.body.firstChild);
        }
    });

    it('should render component', () => {
        const element = createElement('c-component-name', {
            is: ComponentName
        });
        document.body.appendChild(element);
        expect(element).toBeTruthy();
    });
});
```

**For Visualforce Controllers:**
Generate Apex test class:
```apex
@isTest
private class BulkActionControllerTest {
    
    @testSetup
    static void setupTestData() {
        // Create test accounts
        List<Account> testAccounts = new List<Account>();
        for (Integer i = 0; i < 5; i++) {
            testAccounts.add(new Account(
                Name = 'Test Account ' + i,
                Description = 'Initial Description'
            ));
        }
        insert testAccounts;
    }
    
    @isTest
    static void testProcessRecords() {
        // Get test accounts
        List<Account> accounts = [SELECT Id, Name FROM Account LIMIT 5];
        
        // Create StandardSetController
        ApexPages.StandardSetController stdController = 
            new ApexPages.StandardSetController(accounts);
        stdController.setSelected(accounts);
        
        // Instantiate controller
        BulkActionController controller = new BulkActionController(stdController);
        
        Test.startTest();
        
        // Verify selected count
        System.assertEquals(5, controller.getSelectedCount(), 
                          'Should have 5 selected records');
        
        // Process records
        PageReference result = controller.processRecords();
        
        Test.stopTest();
        
        // Verify processing
        List<Account> updatedAccounts = [SELECT Id, Description FROM Account];
        for (Account acc : updatedAccounts) {
            System.assert(acc.Description.contains('Processed on'), 
                         'Description should be updated');
        }
    }
    
    @isTest
    static void testProcessRecords_NoSelection() {
        List<Account> accounts = [SELECT Id FROM Account LIMIT 5];
        
        ApexPages.StandardSetController stdController = 
            new ApexPages.StandardSetController(accounts);
        // Don't select any records
        
        BulkActionController controller = new BulkActionController(stdController);
        
        Test.startTest();
        PageReference result = controller.processRecords();
        Test.stopTest();
        
        // Should return null and show warning
        System.assertEquals(null, result, 'Should return null when no records selected');
        System.assert(ApexPages.hasMessages(), 'Should display warning message');
    }
    
    @isTest
    static void testCancel() {
        List<Account> accounts = [SELECT Id FROM Account LIMIT 1];
        
        ApexPages.StandardSetController stdController = 
            new ApexPages.StandardSetController(accounts);
        
        BulkActionController controller = new BulkActionController(stdController);
        
        Test.startTest();
        PageReference result = controller.cancel();
        Test.stopTest();
        
        System.assertNotEquals(null, result, 'Should return to list view');
    }
}
```

### 8. Deployment Package Structure

Create manifest/package.xml for deployment:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Package xmlns="http://soap.sforce.com/2006/04/metadata">
    <types>
        <members>componentName</members>
        <name>LightningComponentBundle</name>
    </types>
    <types>
        <members>ObjectName.ActionName</members>
        <name>QuickAction</name>
    </types>
    <types>
        <members>ControllerClass</members>
        <name>ApexClass</name>
    </types>
    <types>
        <members>ObjectName.PageLayout</members>
        <name>Layout</name>
    </types>
    <version>61.0</version>
</Package>
```

### 9. Deployment Commands

```bash
# Validate deployment
sf project deploy start --manifest manifest/package.xml --dry-run --target-org [orgAlias]

# Deploy to org
sf project deploy start --manifest manifest/package.xml --target-org [orgAlias]

# Quick deploy (after validation)
sf project deploy quick --job-id [validationId] --target-org [orgAlias]
```

### 10. Post-Conversion Checklist

- [ ] All JavaScript functionality converted to LWC/Visualforce/Apex
- [ ] Quick Actions created for record buttons (if applicable)
- [ ] Visualforce pages created for list view buttons with multi-select support
- [ ] StandardSetController implemented for bulk operations
- [ ] Custom buttons defined in object metadata
- [ ] Components added to page layouts or Lightning pages
- [ ] Test coverage created (LWC tests and/or Apex tests with 75%+ coverage)
- [ ] package.xml includes all dependencies (pages, classes, buttons, layouts)
- [ ] Deployment validated in sandbox
- [ ] User permissions verified for Visualforce pages and Apex classes
- [ ] Original Classic buttons documented for reference
- [ ] List view search layouts updated with new buttons
- [ ] Lightning styling (SLDS) applied to Visualforce pages
- [ ] Migration guide created for end users

## Special Considerations

### For List View Buttons (Visualforce)
- Always use `recordSetVar` attribute in StandardController
- Enable Lightning styling with `lightningStylesheets="true"` and `<apex:slds />`
- Implement proper error handling for bulk operations
- Consider governor limits when processing multiple records
- Use `requireRowSelection="true"` in button definition
- Test with various selection sizes (1, multiple, maximum)

### Security
- Replace hardcoded credentials with Named Credentials
- Use `with sharing` in Apex controllers
- Implement field-level security checks in Apex
- Validate user permissions for bulk operations
- Use `@AuraEnabled(cacheable=true)` with proper access checks for LWC

### Performance
- Use wire adapters for data retrieval when possible (LWC)
- Implement bulkification in Apex controllers
- Add loading spinners for async operations
- Consider batch processing for large record sets
- Use Database.SaveResult for better error handling

### User Experience
- Maintain similar user flow as Classic button
- Add confirmation dialogs where appropriate for bulk actions
- Provide clear success/error messages with record counts
- Ensure mobile responsiveness for Visualforce pages using SLDS
- Show progress indicators for long-running operations

## Example Complete Conversion

### Example 1: Record Button Conversion
For a Classic button that updates a field and navigates:

1. Create LWC component with record context
2. Create Apex controller (if needed for complex logic)
3. Create Quick Action metadata
4. Update page layout to include action
5. Create deployment package
6. Test in sandbox
7. Deploy to production

### Example 2: List View Button Conversion
For a Classic list button that processes multiple records:

1. **Analyze existing JavaScript button:**
```javascript
// Classic List Button JavaScript
{!REQUIRESCRIPT("/soap/ajax/10.0/connection.js")} 
var records = {!GETRECORDIDS($ObjectType.Account)}; 

if (records.length === 0) { 
    alert('Please select at least one record.'); 
} else { 
    // Process records
    for (var i = 0; i < records.length; i++) { 
        var acc = new sforce.SObject("Account"); 
        acc.Id = records[i]; 
        acc.Status__c = 'Processed'; 
        sforce.connection.update([acc]); 
    } 
    alert('Updated ' + records.length + ' records.'); 
    window.location.reload(); 
}
```

2. **Create Visualforce Page:**
```apex
<!-- pages/ProcessAccountsPage.page -->
<apex:page standardController="Account" recordSetVar="accounts" 
           extensions="ProcessAccountsController" 
           lightningStylesheets="true">
    <apex:slds />
    <div class="slds-scope">
        <apex:form>
            <apex:pageBlock title="Process Accounts">
                <apex:pageBlockSection>
                    <apex:outputText value="Ready to process {!selectedCount} account(s)" />
                </apex:pageBlockSection>
                
                <apex:pageMessages />
                
                <apex:pageBlockButtons>
                    <apex:commandButton value="Process" 
                                      action="{!processAccounts}" 
                                      styleClass="slds-button slds-button_brand"/>
                    <apex:commandButton value="Cancel" 
                                      action="{!cancel}" 
                                      styleClass="slds-button slds-button_neutral"/>
                </apex:pageBlockButtons>
            </apex:pageBlock>
        </apex:form>
    </div>
</apex:page>
```

3. **Create Apex Controller:**
```apex
// classes/ProcessAccountsController.cls
public with sharing class ProcessAccountsController {
    private ApexPages.StandardSetController stdController;
    
    public ProcessAccountsController(ApexPages.StandardSetController controller) {
        this.stdController = controller;
    }
    
    public Integer getSelectedCount() {
        return stdController.getSelected().size();
    }
    
    public PageReference processAccounts() {
        List<Account> selectedAccounts = (List<Account>) stdController.getSelected();
        
        if (selectedAccounts.isEmpty()) {
            ApexPages.addMessage(new ApexPages.Message(
                ApexPages.Severity.WARNING, 
                'Please select at least one record.'
            ));
            return null;
        }
        
        List<Account> accountsToUpdate = new List<Account>();
        for (Account acc : selectedAccounts) {
            acc.Status__c = 'Processed';
            accountsToUpdate.add(acc);
        }
        
        try {
            update accountsToUpdate;
            ApexPages.addMessage(new ApexPages.Message(
                ApexPages.Severity.CONFIRM, 
                'Updated ' + accountsToUpdate.size() + ' records.'
            ));
            return stdController.cancel();
        } catch (Exception e) {
            ApexPages.addMessage(new ApexPages.Message(
                ApexPages.Severity.ERROR, 
                'Error: ' + e.getMessage()
            ));
            return null;
        }
    }
    
    public PageReference cancel() {
        return stdController.cancel();
    }
}
```

4. **Create Custom Button in Object Metadata:**
```xml
<!-- objects/Account.object-meta.xml (partial) -->
<webLinks>
    <fullName>Process_Selected_Accounts</fullName>
    <availability>online</availability>
    <displayType>massActionButton</displayType>
    <linkType>page</linkType>
    <masterLabel>Process Accounts</masterLabel>
    <openType>replace</openType>
    <page>ProcessAccountsPage</page>
    <protected>false</protected>
    <requireRowSelection>true</requireRowSelection>
</webLinks>
```

5. **Create Test Class:**
```apex
// See Testing Requirements section above
```

6. **Create package.xml and deploy**
7. **Add button to list view layout in Setup**

Follow this structure to ensure all components are properly organized and deployment-ready in your VS Code SFDX project.

### Compile Time
Issues that may arise during development of the plugin artifact

#### Compilation Fails
* Ensure the libraries are accessible from your development machine, this may require an internet connection to the [Maven repository](https://mvnrepository.com/artifact/com.appian)
* Ensure Core and Client versions that are used for compilation match the support matrix
  * e.g. Client is compiled with a minimum supported version of Core. If a lower version of Core is used then compilation may fail.
* For more information see the developer guide

#### Jar Task Fails
* Ensure no two packages have the same name

---
### Deployment Time
Issues that may arise during installation or deployment of a plugin artifact

#### *Registering Services* error is logged
Not an actual error that will affect the plugin functionality
* Disable Spring Publish Context
* See [this snippet](https://github.com/appian/integration-sdk-examples/blob/b9958f6f4e4030f3296d2656ac0ebeb252c5b129/Client%20API%20enabled%20CSE%20Examples/textDetection/cst/build.gradle#L25) as an example

#### Plugin fails to deploy
* Ensure Java compiler version is 1.8
* Ensure Core and Client versions that are used for compilation match the support matrix for the targeted Appian environment
* For more information see the developer guide

---
### Design Time
Issues that may arise while configuring applications and objects within the Appian Designer

#### Values aren't persisted when loading a Connected System or Integration
* If you are using the Client library and creating a new `SimpleConfiguration` object in `getConfiguration()`: ensure to call `setValue()` with the old values from the `SimpleConfiguration` parameters
* If you are using the Core library: ensure the `State` object is being reused in `getConfigurationDescriptor()`

#### The methods `getConfiguration()` or `getConfigurationDescriptor()` aren’t called when values change in the UI
* Ensure `PropertyDescriptor.refresh()` is set to `RefreshPolicy.ALWAYS`

#### *Can not find class* error message on load of Connected System
* Ensure Core and Client versions that are used for compilation match the support matrix for the targeted Appian environment

#### Name and Description labels are showing as *???myKey???*
* Ensure the resource file is present, in the correct location, and the keys are correct
* For more information see the developer guide

#### Labels are not showing as internationalized
* Ensure that you have provided a corresponding resource file for the new `Locale`
* Ensure you are building a `SimpleConfiguration` or `ConfigurationDescriptor` using `ExecutionContext.getDesignerLocale()`

#### Integration SDK objects not appearing in UI
* Ensure the objects have the `@TemplateId` annotation
* Ensure the objects are registered in the `appian-plugin.xml`
* Ensure `integration-template` and `client-api` elements are nested within their parent `connected-system-template` in the `appian-plugin.xml`.
* For more information see the developer guide

#### Logos not appearing in UI
* Ensure the image type is one of the following: `svg`, `jpg`, `jpeg`, or `png`
* Ensure the images have the correct paths and are named correctly
* For more information see the developer guide

#### 500 Box with *No value present* message
* If you are using the Client library and creating new `LocalTypeDescriptor`: ensure that the `LocalTypeDescriptor` is registered by calling `localTypeProperty()`
* If you are using the Core library: ensure that all Local Types that are used in the `ConfigurationDescriptor` are passed to the `StateGenerator` constructor

#### Properties within `LocalType` are not appearing
* Ensure the `LocalTypeDescriptor.properties()` is not null
* If you are using the Client library and creating new `LocalTypeDescriptor`: ensure that the `LocalTypeDescriptor` is registered by calling `localTypeProerty()`
* If you are using the Core library: ensure that all Local Types that are used in the `ConfigurationDescriptor` are passed to the `ConfigurationDescriptorBuilder.withTypes()` method

#### Error box with a status code of 500 when opening a Integration SDK object
* Ensure that the Integration SDK object is still installed in a plugin
* Ensure the Integration SDK object is abiding by the restrictions in the table at end of this document

---
### Run Time
Issues that may arise when the user is using the Integration SDK objects from within Appian

#### Failures are showing when the Integration SDK objects are being used
* Check the status and settings of all required 3rd party dependencies
  * Proxy, OAuth, keys, credentials, and vpn
  * e.g. Process Modeler throws a 500 internal error indicating that it fails when communicating with the external system
* Ensure all configurations to 3rd party systems are set appropriately
  * e.g. Connection strings, credentials

#### Integration template executes more than once
* If the template executes a `WRITE` action (such as sending a document or inserting data), then the `SimpleIntegrationTemplate`/`IntegrationTemplate` class should be annotated with `@IntegrationTemplateType(IntegrationTemplateRequestPolicy.WRITE)`

#### Integration execution ignores required property
* The required property only enforces requiredness in the Integration Designer
* Ensure the integration execute method contains handling for null values, even the required values

### Other
Some additional details to keep in mind when developing a plugin

#### List of Integration SDK restrictions
Integration SDK Object           | Restrictions
-------------------------------- | --------------------------------------------
Connected Systems                | - Must not implement both `TestableConnectedSystemTemplate` and `OAuthConnectedSystemTemplate` <br/> -  Fields must have a `RefreshPolicy` of `NEVER` <br/> - Fields must not be expressionable <br/> - Fields must not be `LIST` type <br/> - Fields must not have deeply nested Local Types <br/> - Don’t call setErrors(), as errors are ignored
Integrations                     | - Fields must not be `isImportCustomizable` <br/> - Fields must not be encrypted <br/> - Local Types must be expressionable <br/> - ` @TemplateId.majorVersion` annotation is ignored
Choices                          | - Each `Choice` must have a `name` and `value`
PropertyDescriptors              | - Fields that are `DisplayHint.Expression` must be expressionable <br/> - Required fields must not be hidden
EncryptedTextPropertyDescriptors | - Must be `isImportCustomizable`
DocumentPropertyDescriptors      | - Must not be `isImportCustomizable`
ListTypePropertyDescriptors      | - Must be expressionable <br/> - Must not have a placeholder <br/> - ` displayHint()` must be set to `DisplayHint.Expression`
LocalTypePropertyDescriptor      | - Must not have a null type <br/> - Must not be `isImportCustomizable`

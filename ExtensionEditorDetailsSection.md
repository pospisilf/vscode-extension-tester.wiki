![extensionEditorDetailsSection](./images/ExtensionEditorDetailsSections.png)

#### Lookup

```typescript
import { ExtensionEditorDetailsSection } from 'vscode-extension-tester';
...
const extensionEditorDetails = new ExtensionEditorDetailsSection();
```

You can get values using following functions: 
```typescript
await extensionEditorDetails.getCategories();

await extensionEditorDetails.getResources();

await extensionEditorDetails.getMoreInfo();

await extensionEditorDetails.getMoreInfoItem('Identifier');

await extensionEditorDetails.getReadme(); // currently not supported
```


# Issue 2 Documentation: Webhook script compilation status not visible in Integrations editor

## 1) issue
- **Project issue tracker ID/link:** [PLACEHOLDER — add the GitHub issue link/ID you used, e.g., `https://github.com/RocketChat/Rocket.Chat/issues/XXXX`]
- **Title (brief):** Integrations editor does not show webhook script compilation success/error
- **Context / most relevant findings:**
	- Rocket.Chat already compiles webhook scripts on save (when enabled) and persists the result in the integration document as `scriptCompiled` (success) or `scriptError` (failure).
	- The Admin Integrations UI previously did not surface these persisted results, so admins had no immediate feedback after saving a script (leading to confusion and trial-and-error).
- **Fix commit (local reference):** `6f61cbbaae1a84dc4ba6da1eccd506a0a05e7a27` (branch: `feat/webhook-compilation-success`)

## 2) requirements

### User story
As an **admin** managing incoming/outgoing webhook integrations, I want to **see whether my script compiled successfully or failed** after saving, so I can **quickly confirm a working script or fix errors** without guessing.

### Acceptance criteria
- When the webhook script is **enabled** and the last saved script **failed to compile**, the editor shows a **clear error message** near the Script field (at least error name + message).
- When the webhook script is **enabled** and the last saved script **compiled successfully**, the editor shows a **success confirmation** near the Script field.
- Feedback is shown for both **Incoming Webhook** and **Outgoing Webhook** editors.
- UI does not introduce new backend behavior: it only displays already persisted data.

### Screenshots (placeholders)
- **Before:** [PLACEHOLDER — screenshot of Integrations editor without compile feedback]
- **After (success):** [PLACEHOLDER — screenshot showing “Script compiled successfully.” under Script field]
- **After (error):** [PLACEHOLDER — screenshot showing scriptError under Script field]

## 3) source code files

### Directly changed by the fix
- `apps/meteor/client/views/admin/integrations/incoming/IncomingWebhookForm.tsx`
	- Added field-level success/error rendering under the Script textarea based on persisted `webhookData.scriptCompiled` / `webhookData.scriptError`.
- `apps/meteor/client/views/admin/integrations/outgoing/OutgoingWebhookForm.tsx`
	- Same field-level UI for outgoing integrations.
	- Updated component signature to receive `webhookData` so it can display persisted compilation results.
- `apps/meteor/client/views/admin/integrations/outgoing/EditOutgoingWebhook.tsx`
	- Passes `webhookData` into the outgoing form so it can render the compilation state.
- `packages/i18n/src/locales/en.i18n.json`
	- Added translation key `Integration_script_compiled_successfully`.

### Indirectly involved (existing behavior used by the UI)
- `apps/meteor/app/integrations/server/lib/validateOutgoingIntegration.ts`
	- Existing server-side script compilation for outgoing integrations persists `scriptCompiled`/`scriptError`.
- `apps/meteor/app/integrations/server/methods/incoming/addIncomingIntegration.ts`
	- Existing server-side script compilation for new incoming integrations persists `scriptCompiled`/`scriptError`.
- `apps/meteor/app/integrations/server/methods/incoming/updateIncomingIntegration.ts`
	- Existing server-side script compilation for incoming integration updates persists `scriptCompiled`/`scriptError`.
- `packages/core-typings/src/IIntegration.ts`
	- Type definitions for `scriptCompiled?: string` and `scriptError?: Pick<Error, 'name' | 'message' | 'stack'>`.

## 4) design of the fix (UML)

### Sequence diagram (Mermaid UML-style)
```mermaid
sequenceDiagram
		actor Admin as Admin User
		participant UI as Integrations Editor UI
		participant API as Server Method/Validation
		participant DB as Integrations Collection

		Admin->>UI: Edit Script + Save
		UI->>API: Submit integration update
		API->>API: If scriptEnabled && script non-empty && engine not frozen → compile
		alt Compile succeeds
				API->>DB: Persist scriptCompiled, clear scriptError
		else Compile fails
				API->>DB: Persist scriptError, clear scriptCompiled
		end
		UI->>API: Fetch saved integration data (webhookData)
		UI->>UI: Render FieldError if scriptError else FieldHint if scriptCompiled
```

## 5) fix source code

### Summary of what was implemented
- Added **field-level feedback** directly under the Script input:
	- Error: shown when `webhookData.scriptEnabled` is true and `webhookData.scriptError` exists.
	- Success: shown when `webhookData.scriptEnabled` is true and `webhookData.scriptCompiled` exists and `webhookData.scriptError` does not.
- For outgoing integrations, ensured the edit page passes the persisted integration payload into the form so the form can display compile status.
- Added an English i18n key for the success message.

### Patch (unified diff)
Save the following unified diff into a patch file and apply it with `git apply` if needed.

```diff
commit 6f61cbbaae1a84dc4ba6da1eccd506a0a05e7a27 (HEAD -> feat/webhook-compilation-success)
Author: Gonçalo Remelhe <goncaloremelhe@Asus.localdomain>
Date:   Mon Apr 13 14:48:05 2026 +0100

		feat(integrations): show webhook script compilation status

diff --git a/apps/meteor/app/integrations/server/lib/validateOutgoingIntegration.ts b/apps/meteor/app/integrations/server/lib/validateOutgoingIntegration.ts
index d4b1a68af5..9674f9e0eb 100644
--- a/apps/meteor/app/integrations/server/lib/validateOutgoingIntegration.ts
+++ b/apps/meteor/app/integrations/server/lib/validateOutgoingIntegration.ts
@@ -186,8 +186,6 @@ export const validateOutgoingIntegration = async function (
																minified: true,
																comments: false,
												});
-
-                       // TODO: Webhook Integration Editor should inform the user if the script is compiled successfully
												integrationData.scriptCompiled = result?.code ?? undefined;
												integrationData.scriptError = undefined;
								} catch (e) {
diff --git a/apps/meteor/app/integrations/server/methods/incoming/addIncomingIntegration.ts b/apps/meteor/app/integrations/server/methods/incoming/addIncomingIntegration.ts
index 3a7a48835a..7446c3b16f 100644
--- a/apps/meteor/app/integrations/server/methods/incoming/addIncomingIntegration.ts
+++ b/apps/meteor/app/integrations/server/methods/incoming/addIncomingIntegration.ts
@@ -118,8 +118,6 @@ export const addIncomingIntegration = async (userId: string, integration: INewIn
																minified: true,
																comments: false,
												});
-
-                       // TODO: Webhook Integration Editor should inform the user if the script is compiled successfully
												integrationData.scriptCompiled = result?.code ?? undefined;
												delete integrationData.scriptError;
								} catch (e) {
diff --git a/apps/meteor/app/integrations/server/methods/incoming/updateIncomingIntegration.ts b/apps/meteor/app/integrations/server/methods/incoming/updateIncomingIntegration.ts
index 5ce2ffd449..1a95d78fc3 100644
--- a/apps/meteor/app/integrations/server/methods/incoming/updateIncomingIntegration.ts
+++ b/apps/meteor/app/integrations/server/methods/incoming/updateIncomingIntegration.ts
@@ -96,8 +96,6 @@ export const updateIncomingIntegration = async (
																				minified: true,
																				comments: false,
																});
-
-                               // TODO: Webhook Integration Editor should inform the user if the script is compiled successfully
																scriptCompiled = result?.code ?? undefined;
																scriptError = undefined;
																await Integrations.updateOne(
diff --git a/apps/meteor/client/views/admin/integrations/incoming/IncomingWebhookForm.tsx b/apps/meteor/client/views/admin/integrations/incoming/IncomingWebhookForm.tsx
index 166fef8202..f6bf8e343a 100644
--- a/apps/meteor/client/views/admin/integrations/incoming/IncomingWebhookForm.tsx
+++ b/apps/meteor/client/views/admin/integrations/incoming/IncomingWebhookForm.tsx
@@ -319,6 +319,16 @@ const IncomingWebhookForm = ({ webhookData }: { webhookData?: Serialized<IIncomi
																																				)}
																																/>
																												</FieldRow>
+                                                       {webhookData?.scriptEnabled && webhookData?.scriptError && (
+                                                               <FieldError aria-live='assertive' id={`${scriptField}-error`}>
+                                                                       {webhookData.scriptError.name}: {webhookData.scriptError.message}
+                                                               </FieldError>
+                                                       )}
+                                                       {webhookData?.scriptEnabled && webhookData?.scriptCompiled && !webhookData?.scriptError && (
+                                                               <FieldHint id={`${scriptField}-success`}>
+                                                                       {t('Integration_script_compiled_successfully')}
+                                                               </FieldHint>
+                                                       )}
																								</Field>
																				</FieldGroup>
																</AccordionItem>
diff --git a/apps/meteor/client/views/admin/integrations/outgoing/EditOutgoingWebhook.tsx b/apps/meteor/client/views/admin/integrations/outgoing/EditOutgoingWebhook.tsx
index de75c0b39b..96f8c9a818 100644
--- a/apps/meteor/client/views/admin/integrations/outgoing/EditOutgoingWebhook.tsx
+++ b/apps/meteor/client/views/admin/integrations/outgoing/EditOutgoingWebhook.tsx
@@ -150,7 +150,7 @@ const EditOutgoingWebhook = ({ webhookData }: EditOutgoingWebhookProps) => {
												)}
												<PageScrollableContentWithShadow is='form' id={formId} onSubmit={handleSubmit(handleSave)}>
																<FormProvider {...methods}>
-                                       <OutgoingWebhookForm />
+                                       <OutgoingWebhookForm webhookData={webhookData} />
																</FormProvider>
												</PageScrollableContentWithShadow>
												<PageFooter isDirty={isDirty}>
diff --git a/apps/meteor/client/views/admin/integrations/outgoing/OutgoingWebhookForm.tsx b/apps/meteor/client/views/admin/integrations/outgoing/OutgoingWebhookForm.tsx
index ad603c04a3..f36b6e5806 100644
--- a/apps/meteor/client/views/admin/integrations/outgoing/OutgoingWebhookForm.tsx
+++ b/apps/meteor/client/views/admin/integrations/outgoing/OutgoingWebhookForm.tsx
@@ -1,4 +1,4 @@
-import type { IOutgoingIntegration } from '@rocket.chat/core-typings';
+import type { IOutgoingIntegration, Serialized } from '@rocket.chat/core-typings';
 import type { SelectOption } from '@rocket.chat/fuselage';
 import {
				FieldError,
@@ -52,7 +52,7 @@ type EditOutgoingWebhookPayload = Pick<
				| 'runOnEdits'
 >;
 
-const OutgoingWebhookForm = () => {
+const OutgoingWebhookForm = ({ webhookData }: { webhookData?: Serialized<IOutgoingIntegration> }) => {
				const { t } = useTranslation();
 
				const {
@@ -418,6 +418,16 @@ const OutgoingWebhookForm = () => {
																																				)}
																																/>
																												</FieldRow>
+                                                       {webhookData?.scriptEnabled && webhookData?.scriptError && (
+                                                               <FieldError aria-live='assertive' id={`${scriptField}-error`}>
+                                                                       {webhookData.scriptError.name}: {webhookData.scriptError.message}
+                                                               </FieldError>
+                                                       )}
+                                                       {webhookData?.scriptEnabled && webhookData?.scriptCompiled && !webhookData?.scriptError && (
+                                                               <FieldHint id={`${scriptField}-success`}>
+                                                                       {t('Integration_script_compiled_successfully')}
+                                                               </FieldHint>
+                                                       )}
																								</Field>
																								<Field>
																												<FieldLabel>{t('Responding')}</FieldLabel>
diff --git a/packages/i18n/src/locales/en.i18n.json b/packages/i18n/src/locales/en.i18n.json
index 4def1e5f87..86a154931d 100644
--- a/packages/i18n/src/locales/en.i18n.json
+++ b/packages/i18n/src/locales/en.i18n.json
@@ -2668,6 +2668,7 @@
	 "Integration_Advanced_Settings": "Advanced Settings",
	 "Integration_Delete_Warning": "Deleting an Integrations cannot be undone.",
	 "Integration_History_Cleared": "Integration History Successfully Cleared",
+  "Integration_script_compiled_successfully": "Script compiled successfully.",
	 "Integration_Incoming_WebHook": "Incoming WebHook Integration",
	 "Integration_New": "New Integration",
	 "Integration_Outgoing_WebHook": "Outgoing WebHook Integration",
```

## 6) submit the fix
- **Submission method:** Pull Request on GitHub
- **PR link:** [PLACEHOLDER — add your PR URL]
- **CLA:** Rocket.Chat uses CLA Assistant; you may be prompted to sign it when opening the PR (add confirmation screenshot/link if your report needs it).
- **PR description (suggested):**
	- Explain that the backend already persists `scriptCompiled`/`scriptError` and this change only surfaces it in the UI.
	- Mention both incoming and outgoing editors are covered.
	- Mention i18n key added for success message.

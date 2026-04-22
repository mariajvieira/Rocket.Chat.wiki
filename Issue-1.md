# Issue #1: Refactor: Migrate Add Existing Channels Modal to GenericModal


## The issue

The Add Existing Channels modal in the Teams contextual bar was implemented through a manual composition of low-level modal primitives from @rocket.chat/fuselage. Although this implementation worked correctly, the Rocket.Chat codebase already provides a higher-level GenericModal component that encapsulates the same structure with standardized styling, accessibility, and behavior. As a result, this part of the interface was inconsistent with other team management modals and required unnecessary boilerplate.

This issue was addressed in the GitHub branch refactor/add-existing-modal-use-generic-modal. The main goal of the refactor was to migrate the modal to GenericModal while preserving the existing user flow, form behavior, callbacks, permissions, and API interactions.

**GitHub PR:** [`refactor/add-existing-modal-use-generic-modal`](https://github.com/RocketChat/Rocket.Chat/pull/40089)


## Requirements

This contribution is part of the Rocket.Chat web application, specifically in the Teams feature that allows users to add existing channels to a team.

The expected interaction flow is the following:
1. The user opens a Team room.
2. The user opens the Team Channels panel from the room toolbox.
3. The user clicks the Add existing button in the contextual bar footer.
4. A modal opens to allow channel selection.
5. The user selects one or more channels and confirms the action.
6. The system calls the /v1/teams.addRooms endpoint.
7. On success, a toast is displayed, the modal is closed, and the channel list is refreshed.

To be considered correct, the refactor had to preserve all existing form behavior, including form state, validation, and disabled button logic. It also had to maintain success and error toast notifications, keep the onClose and reload callbacks functional, avoid any visible UI or user flow changes, preserve the existing API endpoint, and maintain the move-room-to-team permission check.


## Design of the fix

The solution consisted of replacing the custom modal composition with the GenericModal abstraction already used elsewhere in the project. Previously, the component explicitly declared low-level structural elements such as ModalHeader, ModalTitle, ModalClose, ModalContent, ModalFooter, and ModalFooterControllers, as well as the action buttons for cancel and confirm.

In the refactored version, these responsibilities were delegated to GenericModal through props such as title, cancelText, confirmText, onCancel, onClose, onDismiss, and confirmDisabled. This allowed the component to preserve the same modal behavior while reducing boilerplate and aligning the implementation with other team-related modals.

The form submission logic was kept unchanged by preserving the existing wrapperFunction, which still wraps the modal in a <Box is='form'> element and submits through react-hook-form. The autocomplete field for room selection and the callback responsible for calling /v1/teams.addRooms, dispatching toast notifications, reloading the list, and closing the modal were also preserved.


## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    AddExistingModal Component               │
├─────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │ BEFORE: Modal Composition (Custom Structure)      │     │
│  ├────────────────────────────────────────────────────┤     │
│  │ <Modal wrapperFunction={form}>                     │     │
│  │   <ModalHeader>                                    │     │
│  │     <ModalTitle>Team_Add_existing_channels</...>  │     │
│  │     <ModalClose onClick={onClose} />              │     │
│  │   </ModalHeader>                                   │     │
│  │   <ModalContent>                                   │     │
│  │     <Field><FieldLabel>Channels</...>            │     │
│  │     <Controller render={AutoComplete} />          │     │
│  │   </ModalContent>                                  │     │
│  │   <ModalFooter>                                    │     │
│  │     <ModalFooterControllers>                       │     │
│  │       <Button onClick={onClose}>Cancel</...>      │     │
│  │       <Button type='submit' disabled={...}>Add</.. │     │
│  │     </ModalFooterControllers>                      │     │
│  │   </ModalFooter>                                   │     │
│  │ </Modal>                                            │     │
│  └────────────────────────────────────────────────────┘     │
│                                                               │
│  ┌────────────────────────────────────────────────────┐     │
│  │ AFTER: GenericModal (Higher-Level Component)      │     │
│  ├────────────────────────────────────────────────────┤     │
│  │ <GenericModal                                       │     │
│  │   title={t('Team_Add_existing_channels')}          │     │
│  │   icon={null}                                       │     │
│  │   variant='warning'                                 │     │
│  │   onCancel={onClose}                               │     │
│  │   onClose={onClose}                                │     │
│  │   onDismiss={onClose}                              │     │
│  │   cancelText={t('Cancel')}                          │     │
│  │   confirmText={t('Add')}                            │     │
│  │   confirmDisabled={!isDirty}                        │     │
│  │   wrapperFunction={(props) =>                       │     │
│  │     <Box is='form' onSubmit={handleSubmit} {...}> │     │
│  │   }                                                 │     │
│  │ >                                                   │     │
│  │   <Field>...</Field>  {/* Content only */}         │     │
│  │ </GenericModal>                                     │     │
│  └────────────────────────────────────────────────────┘     │
│                                                               │
└─────────────────────────────────────────────────────────────┘
```

## Component Interaction Flow

```
TeamsChannelsWithData
    ↓
  handleAddExisting() [useEffectEvent]
    ↓
  setModal(<AddExistingModal ... />)
    ↓
AddExistingModal (GenericModal)
    ├─ title: "Team_Add_existing_channels"
    ├─ onCancel → onClose()
    ├─ onConfirm → handleAddChannels()
    │   ├─ POST /v1/teams.addRooms
    │   ├─ dispatchToastMessage (success/error)
    │   └─ reload() & onClose()
    └─ <Field>
       └─ <RoomsAvailableForTeamsAutoComplete />
```


## Source code files

### Primary file (modified):
- **`apps/meteor/client/views/teams/contextualBar/channels/AddExistingModal/AddExistingModal.tsx`**
  - Main component updated to use `GenericModal` instead of `Modal` composition

### Related files (unchanged, but reference the modal):
- **`apps/meteor/client/views/teams/contextualBar/channels/TeamsChannelsWithData.tsx`** (line 38)
  - Renders `AddExistingModal` when user clicks "Add existing" button
  - Passes `teamId`, `onClose`, and `reload` props
  
- **`apps/meteor/client/views/teams/contextualBar/channels/TeamsChannels.tsx`** (lines 133-137)
  - Provides the "Add existing" button that triggers modal open
  - Button disabled if user lacks `move-room-to-team` permission

- **`apps/meteor/client/views/teams/contextualBar/channels/AddExistingModal/RoomsAvailableForTeamsAutoComplete.tsx`**
  - Child component: autocomplete field for channel selection
  - Unchanged by this refactor

### Reference implementations:
- **`apps/meteor/client/views/teams/contextualBar/info/DeleteTeam/DeleteTeamConfirmation.tsx`**
  - Example: `GenericModal` usage pattern for teams (shows how to structure props)

- **`packages/ui-client/src/components/Modal/GenericModal/GenericModal.tsx`**
  - `GenericModal` component definition
  - Props: `variant`, `title`, `onCancel`, `onConfirm`, `confirmText`, `cancelText`, `icon`, `wrapperFunction`


## Fix source code

### Patch File

```diff
--- a/apps/meteor/client/views/teams/contextualBar/channels/AddExistingModal/AddExistingModal.tsx
+++ b/apps/meteor/client/views/teams/contextualBar/channels/AddExistingModal/AddExistingModal.tsx
@@ -1,17 +1,10 @@
 import type { IRoom } from '@rocket.chat/core-typings';
 import {
 	Box,
-	Button,
 	Field,
 	FieldLabel,
-	Modal,
-	ModalClose,
-	ModalContent,
-	ModalFooter,
-	ModalFooterControllers,
-	ModalHeader,
-	ModalTitle,
 } from '@rocket.chat/fuselage';
+import { GenericModal } from '@rocket.chat/ui-client';
 import { useToastMessageDispatch, useEndpoint } from '@rocket.chat/ui-contexts';
 import { memo, useCallback } from 'react';
 import { useForm, Controller } from 'react-hook-form';
@@ -28,7 +21,6 @@ type AddExistingModalProps = {
 	reload?: () => void;
 };
 
-// TODO: Use GenericModal instead of Modal
 const AddExistingModal = ({ teamId, onClose, reload }: AddExistingModalProps) => {
 	const { t } = useTranslation();
 	const dispatchToastMessage = useToastMessageDispatch();
@@ -55,27 +47,23 @@ const AddExistingModal = ({ teamId, onClose, reload }: AddExistingModalProps) =
 	);
 
 	return (
-		<Modal
+		<GenericModal
+			variant='warning'
 			aria-label={t('Team_Add_existing_channels')}
+			icon={null}
+			title={t('Team_Add_existing_channels')}
+			cancelText={t('Cancel')}
+			confirmText={t('Add')}
+			onCancel={onClose}
+			onClose={onClose}
+			onDismiss={onClose}
+			confirmDisabled={!isDirty}
 			wrapperFunction={(props) => <Box is='form' onSubmit={handleSubmit(handleAddChannels)} {...props} />}
 		>
-			<ModalHeader>
-				<ModalTitle>{t('Team_Add_existing_channels')}</ModalTitle>
-				<ModalClose onClick={onClose} />
-			</ModalHeader>
-			<ModalContent>
-				<Field mbe={24}>
-					<FieldLabel>{t('Channels')}</FieldLabel>
-					<Controller
-						control={control}
-						name='rooms'
-						render={({ field: { value, onChange } }) => <RoomsAvailableForTeamsAutoComplete value={value} onChange={onChange} />}
-					/>
-				</Field>
-			</ModalContent>
-			<ModalFooter>
-				<ModalFooterControllers>
-					<Button onClick={onClose}>{t('Cancel')}</Button>
-					<Button disabled={!isDirty} type='submit' primary>
-						{t('Add')}
-					</Button>
-				</ModalFooterControllers>
-			</ModalFooter>
-		</Modal>
+			<Field mbe={24}>
+				<FieldLabel>{t('Channels')}</FieldLabel>
+				<Controller
+					control={control}
+					name='rooms'
+					render={({ field: { value, onChange } }) => <RoomsAvailableForTeamsAutoComplete value={value} onChange={onChange} />}
+				/>
+			</Field>
+		</GenericModal>
 	);
 };
```

### Key Changes Explained

| Aspect | Before | After |
|--------|--------|-------|
| **Container** | `<Modal>` | `<GenericModal>` |
| **Header** | `<ModalHeader><ModalTitle>{title}</ModalTitle><ModalClose /></ModalHeader>` | `title={t(...)}` + `icon={null}` prop |
| **Content** | `<ModalContent>...</ModalContent>` | Direct children (content only) |
| **Footer** | Manual `<ModalFooter><ModalFooterControllers><Button...>` | `cancelText`, `confirmText`, `onCancel`, `confirmDisabled` props |
| **Form submission** | Form wrapper via `wrapperFunction` | Same: `wrapperFunction` preserved |
| **Close handler** | `<ModalClose onClick={onClose} />` | `onClose={onClose}` + `onDismiss={onClose}` |
| **Imports** | 11 fuselage components + 1 ui-client | 1 ui-client (GenericModal) + 5 fuselage components |

### Benefits

This refactor reduced boilerplate in the modal structure while keeping the same behavior visible to the user. It also improved consistency with other team-related modals already based on GenericModal, which makes the code easier to maintain over time.

Because the business logic was preserved, the refactor introduced no changes to permissions, endpoint usage, validation behavior, toast notifications, or reload/close callbacks.

## Testing & Verification

Manual verification confirmed that the modal still opens correctly from the Add existing action, the autocomplete field remains functional, the confirm button stays disabled until channels are selected, and submission still triggers the expected success and error toasts.

The same verification also confirmed that the modal closes correctly on cancel, closes after a successful submission, refreshes the channel list through the existing callback, and preserves the original permission and API behavior.

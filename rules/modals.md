# Modal Pattern

Use `modalStore.openModal()` with ad-hoc components:

```tsx
const modalStore = useModal();
modalStore.openModal('MyModal', {
    component: <MyModal isOpen onClose={() => modalStore.closeModal('MyModal')} />
});
```

Avoid: `openGlobalModal` (requires global registration), inline `isOpen` state (couples lifecycle to component).

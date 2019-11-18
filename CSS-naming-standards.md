> This standard definition is currently **work in progress**.

# Naming standards

Codidact CSS uses atomic classes and components.

## Atomic classes

Atomic classes are named with `.has-[Property]-[Value]`. property names are either single words or multiple, separated by dash.

**Examples:**

    .has-color-red
    .has-font-size-5
    .has-display-none

Modifiers (e.g. class is only applied on mobile) are specified by adding `__[Modifier]` to the default class name.

**Examples:**

    .has-font-size-5__sm
    .has-display-none__lg

There are these modifiers:

- `sm` - small screens only (32rem)
- `md` - medium screens only (56rem)
- `lg` - large screens only (72rem)
- `h` - only on hover

## Components

Components follow the [BEM principles](https://css-tricks.com/bem-101/).

### Blocks

All components (blocks) follow this pattern: `.[Block]`

**Examples:**

    .modal
    .alert

## Elements

Elements that are individual parts of a component follow this pattern: `.[Block]-[Element]`

**Examples:**

    .modal-header
    .modal-footer

## Modifiers

Blocks and elements can be modified *only* using modifiers. They follow this pattern: `.is-[Modifier]`

**Examples:**

    .alert.is-danger
    .modal.is-with-backdrop
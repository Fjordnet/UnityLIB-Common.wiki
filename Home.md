# UnityLIB-Common

## Introduction

#### Overview

UnityLIB-Common is a collection of reusable components, extension methods, and utilities to accelerate development of Unity projects. It is intended as an extension of vanilla Unity functionality: augmenting what's there and adding what's missing. The library is designed to be lightweight and as unobtrusive to existing projects as possible.

#### Getting Started

###### Installation

1. To make use of UnityLIB-Common, add it as a submodule to your Unity project.

```
git submodule add https://github.com/Fjordnet/UnityLIB-Common.git Assets/Fjord/UnityLIB-Common
```

## Library Overview

UnityLIB-Common is currently organized as follows. Additional folders for new scripts that do not fit into any of these categories is permissible with adequate reasoning.
- **Attributes**: classes derived from System.Attribute or its derived classes.
- **Components**: classes derived from UnityEngine.MonoBehaviour.
- **Data**: classes intended to encapsulate data as assets. Examples include [[ColorAsset]] and [[CurveAsset]].
- **Editor**: editor windows and property drawers.
- **Enums**: common states wrapped into their own enumerations. Examples include [[ButtonState]] (down, hold, up) and [[Direction4]] (up, down, left, right).
- **Events**: houses the [[EventDispatcher]] and related scripts.
- **EventTriggers**: custom event triggers that tie into UnityEngine.EventSystems.
- **Extensions**: extension methods for common types as well as custom types defined in UnityLIB-Common.
- **Services**: classes that provide specific services meant to be accessed application wide. Examples include [[ExternalConfiguration]] and [[DataCache]].
- **Tweens**: wrapper classes around tween behavior and functionality.
- **Types**: custom data types.
- **UnityEvents**: concrete classes deriving from UnityEvent<T> that specify common generic parameters.
- **Utilities**: utility methods that either utilize existing types or extend functionality of existing types but don't qualify as extension methods.

## Contributing

Make sure to fork the repository and make your contributions there, then submit a pull request. If approved, it will be merged into the master branch.

Be sure to follow all existing standards for code style, namespaces, and folder structure.

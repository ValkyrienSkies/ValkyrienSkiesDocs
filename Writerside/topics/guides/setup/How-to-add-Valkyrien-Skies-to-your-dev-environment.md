
<link-summary>
In this guide, we'll add Valkyrien Skies to an existing development environment or template mod.
</link-summary>

# How to add Valkyrien Skies to your dev environment

> If you're starting a new addon and don't have an existing development environment, see [](Develop-your-first-addon.md)
>
{style="note"}

In this guide, we'll add Valkyrien Skies to an existing development environment or template mod.

## Before you start

Make sure that you:

- Have an existing Minecraft mod development environment.
- Have [installed the prerequisites for addon development](How-to-install-the-prerequisites-for-addon-development-on-Windows.md).

It's recommended that you:

- Use IntelliJ IDEA.
- Do not use Eclipse, Visual Studio Code or any other IDE. 
  > IDEs other than IntelliJ IDEA have poor support for Minecraft modding gradle plugins, Kotlin, and are uncommon in
  > the modding community, which will make your life difficult. 
  
## How to add Valkyrien Skies to ForgeGradle

1. Open your `build.gradle` (Groovy) or `build.gradle.kts` (Kotlin) file.
2. <include from="snippets.md" element-id="gradle_add_repository"/>
3. Find the `dependencies` block and add Valkyrien Skies as a dependency. It should look like this:
    <tabs group="ktg">
    <tab title="Groovy" group-key="groovy">
    <code-block lang="Groovy">
    dependencies {
        // ... your other dependencies
        implementation("org.valkyrienskies.core:api:${vs_core_version}") { transitive = false
        exclude group: 'org.joml', module: ''
        }
        implementation("org.valkyrienskies.core:internal:${vs_core_version}") { transitive = false
            exclude group: 'org.joml', module: ''
        }
        implementation("org.valkyrienskies.core:util:${vs_core_version}") { transitive = false
            exclude group: 'org.joml', module: ''
        }
        implementation("org.valkyrienskies.core:impl:${vs_core_version}") { transitive = false
            exclude group: 'org.joml', module: ''
        }
        implementation fg.deobf("org.valkyrienskies:valkyrienskies-120-forge:${vs2_version}") { transitive = false
            exclude group: 'org.valkyrienskies.core', module: ''
        }
    }
    </code-block>
    </tab>
    <tab title="Kotlin" group-key="kotlin">
    <code-block lang="Kotlin">
    dependencies {
        // ... your other dependencies
        implementation("") {
            isTransitive = false
        }
    }
    </code-block>
    </tab>
    </tabs>

Your `vs2_version` gradle property should be in the format `release+hash` (where `hash` is cut off to 10 characters). 
Or if you're using a release version, just the `release` with no hash should work.

Examples: 
- `2.4.13+e2c8719fde` (points to [this commit](https://github.com/ValkyrienSkies/Valkyrien-Skies-2/blob/e2c8719fdebaafd5d33166753d7ff89a1637b557/gradle.properties#L6))
- `2.4.10` (points to [this release](https://github.com/ValkyrienSkies/Valkyrien-Skies-2/blob/release/2.4.10))

Use the `vs_core_version` from the `gradle.properties` of the public VS version you are using.

Latest public release: [![Latest Release](https://img.shields.io/github/v/release/ValkyrienSkies/Valkyrien-Skies-2?display_name=tag&label=%20)](https://github.com/ValkyrienSkies/Valkyrien-Skies-2/releases/latest)

Latest commit hash: [![Latest Commit](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Frepos%2FValkyrienSkies%2FValkyrien-Skies-2%2Fcommits%2F1.20.1%2Fmain&query=%24.sha&label=%20&color=blue)](https://github.com/ValkyrienSkies/Valkyrien-Skies-2/commits/1.20.1/main)

# Stellar Theme (SUI): Towards a Comprehensive UI/UX Mode

## Introduction to SUI Design Language

SUI (Stellar User Interface) is a sci-fi inspired user interface design language. It is characterized by its distinctive visual style and unique interaction paradigm:

1.  **Color Palette:** Dominated by a vibrant yet organized use of primary and secondary colors, often with warm yellows, cool blues, and reds, alongside grays and blacks for background and text. The colors are functional, indicating status, availability, or categories of information.
2.  **Typography:** Features a clear, sans-serif typeface (often identified as a variation of Helvetica or similar) with all-caps text, contributing to a sense of functional clarity and a futuristic aesthetic.
3.  **Rounded Rectangles & Blocks:** The most iconic visual element. Information and controls are presented within clearly defined, often rounded, rectangular blocks. These blocks serve to segment content, indicate interactive areas, and provide a strong visual hierarchy.
4.  **Non-Skeuomorphic Design:** SUI eschews real-world metaphors, opting for a purely functional and abstract representation of data and controls. It emphasizes digital clarity over mimicking physical objects.
5.  **Functionality Blocks:** Each block typically has a specific function or displays a particular data set, often labeled clearly. Interaction usually involves touching these blocks, which might change color, emit a sound, or animate to indicate state change.
6.  **Hierarchical Navigation:** Information is accessed through a logical, often block-based, hierarchy, allowing users to drill down into details without losing context.

## Current Stellar Theme as a Visual Adaptation

The "Stellar Theme" initiated in Todoro is a visual adaptation, incorporating sci-fi design elements:

*   **Color Scheme:** It utilizes a high-contrast, sci-fi inspired color palette (e.g., `DeepSpaceBlack`, `StellarBlue`, `WarningRed`) that echoes functional vibrancy.
*   **Typography:** We've aimed for clean, sans-serif typography, potentially in all-caps for labels, to enhance the futuristic feel.
*   **Basic Theming:** Currently, it modifies core Material Design components (like `Surface`, `Text`, `Button`) to adopt these colors and typography within the existing application structure.

## Expanding to a Comprehensive "Stellar Mode" UI/UX

To truly leverage the SUI inspiration, "Stellar Mode" should evolve beyond just a visual theme to become a comprehensive **UI/UX Mode**. This implies changes not only in *how things look* but also in *how users interact* and *how information is structured and presented*.

### Key Pillars of a Comprehensive Stellar Mode:

1.  **Interaction Model:**
    *   **Tactile Feedback:** Incorporate subtle haptic feedback (vibrations) on touch interactions, mimicking physical button presses from a futuristic console.
    *   **Sound Design:** Implement a distinct sound set for interactions (button presses, data loading, notifications), avoiding generic system sounds. These sounds should be clean, digital, and non-intrusive, consistent with the sci-fi aesthetic.
    *   **Animation:** Use minimalist, functional animations. Transitions between screens or states should involve clean slides, fades, or block expansions rather than complex skeuomorphic effects. Animations should be quick and convey system responsiveness.
    *   **Touch Targets:** Ensure clearly defined, often generous, touch targets for all interactive elements, consistent with console interfaces.

2.  **Information Density & Hierarchy:**
    *   **Block-based Layouts:** Redesign screen layouts to explicitly utilize SUI-style functional blocks. Each block would be dedicated to a specific piece of information or a set of related controls.
        *   **Todoro:** A task details screen could have blocks for "Task Title," "Due Date," "Location," "Pomodoro Status," "Linked Document."
        *   **LegatoPages:** A PDF viewer could have blocks for "Page Number," "Annotations," "Navigation Controls," "Collaborators."
    *   **Visual Prioritization:** Use color, size, and position of blocks to instantly convey the most important information or actionable items. Less critical information can be nested within blocks or revealed on demand.
    *   **Data Visualization:** Where statistics or trends are shown (e.g., Todoro Stats screen), utilize SUI-inspired graphs and data displays (e.g., segmented bars, clean line graphs with grid overlays) that prioritize clarity and function over artistic flair.

3.  **Navigation & Modality:**
    *   **Contextual Navigation:** Navigation elements (buttons, labels) should be integrated directly into the functional blocks, making navigation feel like direct interaction with the information itself, rather than separate UI chrome.
    *   **Modal Dialogs:** Redesign dialogs and alerts to fit the block-based, high-contrast aesthetic. Confirmation dialogs might appear as distinct, central blocks with clear "ACCEPT" / "REJECT" options.

4.  **Cross-App Consistency (Unified Experience):**
    *   **Bridging Todoro & LegatoPages:** A comprehensive Stellar Mode would provide a seamless UI/UX language across both applications. When switching from Todoro to LegatoPages via a linked document, the user experience would remain consistent, reinforcing the idea of a unified "Flux Zen" operating environment.
    *   **Shared Components:** Certain common components (e.g., input fields, buttons, progress indicators) would maintain the Stellar Mode aesthetic across both apps, building user familiarity.

## Concrete SUI (Stellar UI) Suggestions for Todoro (TD) and LegatoPages (LP)

### Todoro (TD)

*   **Task List Visualization:**
    *   **"Folders" of Tags/Tasks:** Implement a visual metaphor of SUI-style animated "folders" for task categories or tags. When a "folder" (a colored rectangular block) is tapped, it could expand with a smooth, geometric animation to reveal the tasks within, its color shifting subtly.
    *   **Dynamic Color Coding:** Task cards could dynamically change their background/border color based on urgency, importance, or due date proximity, using the SUI palette to provide quick visual cues. E.g., `WarningRed` for overdue, `StellarBlue` for urgent, `PriorityYellow` for important.
    *   **Pomodoro Timer Integration:** The Pomodoro timer could be represented as a SUI-style progress bar or a circular element, filling with a vibrant color as time progresses, with clear, large SUI numerals. Sound cues for session start/end would be SUI-specific.
*   **Stats Screen:**
    *   **Block-based Metrics:** Each key statistic (e.g., "Total Tasks," "Completed Pomodoros," "Average Session Duration") would reside in its own SUI-style block.
    *   **Data Grids & Indicators:** Progress and historical data could be shown using simple, high-contrast SUI-like grids, perhaps with illuminated segments or simple bar graphs within blocks. Animated transitions when data updates.

### LegatoPages (LP)

*   **Document Controls:**
    *   **Navigation Blocks:** Page navigation (next/previous page), zoom controls, and fit-to-width/height options could be presented as distinct, interactive SUI blocks along the screen edges. Tapping them would trigger a corresponding sound effect and visual feedback.
    *   **Annotation Tools Panel:** The annotation toolbar (pen, highlighter, eraser) could slide in as a multi-segment SUI panel from the side or bottom, with each tool icon clearly displayed within its own colored block.
*   **Collaboration UI:**
    *   **User Presence Indicators:** When collaborating, other users might appear as small, colored SUI-style indicators on the screen or in a dedicated side panel, perhaps with their current page or active annotation tool highlighted.
*   **Linked Document Experience:**
    *   When opening a linked document from Todoro, LegatoPages could briefly display a "Loading Task Document" message in SUI typography within a SUI-style block, transitioning smoothly into the PDF viewer.

## Extended UI Paradigms

### Configurable Semi-Transparent "Glass" Panels
SUI components should support a "Glass" mode for non-critical information overlays.
1.  **Visual Stack:** These panels utilize `backdrop-filter: blur(10px)` and a low-alpha background (e.g., `rgba(18, 18, 18, 0.6)`).
2.  **Contextual Backgrounds:** They are designed to sit in front of dynamic "Deep Space" backgrounds.
    *   **Celestial Data:** Can display real-time astronomical information (phase of the moon, star maps based on time/location) as subtle, low-contrast watermarks or corner widgets.
    *   **Content Metadata:** For reading or media applications, these panels can show ephemeral data like current page numbers, chapter titles, or bitrate without breaking the user's flow.
3.  **Interaction:** These panels are typically "Click-Through" unless explicitly focused, serving as a secondary informational layer.

### Consistency & Accessibility
- **Monochrome Utility:** Primary system controls should favor monochrome or high-contrast utility colors (Steel Gray, White, WarpCore Cyan) to ensure visibility on both light and dark backgrounds.
- **Guideline Adherence:** Component shapes must follow standard OS rounded-rectangle norms (sharper radii for high-density engineering data, softer for consumer-facing hubs).

## Platform Implementations

### Unity (MVP Architecture)
Generic SUI patterns are housed in `SUI.Unity.Patterns`.
1.  **3D Carousel (Donut):** Used for primary module or content selection. Implements `IDragHandler` for rotation and utilizes depth-based sorting/scaling. Children must maintain identity rotation (Billboarding).
2.  **Holographic Overlays:** Interactive UI elements should utilize the `HologramUI` shader with flicker and scan-line effects to provide tactile feedback during drags or placement.

### Android (Jetpack Compose)
Core SUI implementation is found in `com.fluxzen.ui_design`.
1.  **Display Strategies:** Utilizes a `DisplayModeStrategy` pattern to adapt SUI components between `EInk` (monochrome, high-contrast) and `Stellar` (RGB, glowing) modes.
2.  **Elbow Navigation:** Standardized "Elbow" connectors for hierarchical data trees, ensuring visual consistency across complex engineering views.
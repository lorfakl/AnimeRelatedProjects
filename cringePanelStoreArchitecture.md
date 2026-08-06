

## Architectural Specification: Standalone E-Commerce Store & Headless Delivery

**Target Frameworks:** Node.js (Express) | HTMX | Google `<model-viewer>`
**Integrations:** Stripe Hosted Checkout | Stripe Webhooks | Resend (Email Provider) | Cloud Storage SDK

### 1. Architectural Overview & Philosophy

This specification outlines a decoupled, server-rendered micro-storefront that operates entirely outside of the existing React frontend. It leverages HTMX for dynamic content loading, Stripe for payment orchestration, and automated emails for digital asset delivery, ensuring a zero-UI post-purchase flow.

### 2. The React / HTMX Boundary (Crucial Constraint)

| Framework | Domain/Route | Responsibility | DOM Control |
| --- | --- | --- | --- |
| React App | `panel-site.com/` | Existing site functionality. | Exclusive Virtual DOM control. |
| Node.js Server | `store.panel-site.com/` (or `/store`) | HTML rendering, HTMX processing, and Webhooks. | Standard HTML/Browser control. |

* **Rule of Isolation:** The React frontend will not execute any fetch requests for 3D viewer data. It will simply contain a standard HTML `href` linking users to the Node.js store endpoint.
* **HTMX Injection:** HTMX will only operate on the pages explicitly served by the Node.js backend to prevent Virtual DOM conflicts.

### 3. Server-Rendered Storefront (Node.js & HTMX)

The backend must serve a unified HTML template that acts as the storefront.

* **Template Engine:** Utilize a lightweight server-side template engine (like EJS or Pug) to render the initial HTML shell.
* **The HTMX Trigger:** The server template will include a list of available 3D models. Clicking a model triggers an HTMX `GET` request to the backend.
* **The HTMX Response:** The Node.js server responds to the HTMX request by returning a partial HTML string containing:
* The `<model-viewer>` web component with the `src` pointing to the low-poly preview model.
* The model's description, lore, and price.
* A "Buy Now" form that POSTs to the Stripe checkout creation endpoint.



### 4. Payment Orchestration & Fulfillment

* **Checkout Initiation:** When the user clicks "Buy Now" on the injected HTMX component, the server generates a Stripe Hosted Checkout session matching the selected item and redirects the browser to the Stripe URL.
* **Webhook Listener:** The Node.js server must expose an HTTPS endpoint specifically for `checkout.session.completed` events.
* **Signature Verification:** The raw request body must be preserved using Express middleware to cryptographically verify the Stripe webhook signature.
* **Headless Delivery:** Upon successful verification, the backend executes the following synchronous steps:
1. Generates a time-limited, presigned download URL from the storage bucket.
2. Compiles an HTML email template containing a "Thank You" message and the secure download link.
3. Dispatches the email to the `customer_details.email` address provided in the Stripe webhook payload.



## Architectural Specification: 3D Printing Model Catalog & Store Routing

**Target Framework:** React (Vanilla JS)
**Responsibility:** Static Catalog Rendering & Traffic Routing


**Integration Boundary:** `panel-site.com` (React) -> `store.panel-site.com` (Node.js/HTMX) 

### 1. Architectural Overview & Philosophy

This specification outlines the creation of a static "3D Model Directory" component within the existing React frontend. Its sole purpose is to display a grid of 3D printing assets discussed during the panel. It acts as a routing crossroad: third-party models link out to external repositories (e.g., MakerWorld, Thingiverse), while proprietary models direct traffic to the isolated, server-rendered micro-storefront.

### 2. The Catalog Data Schema

To keep the React component stateless and easily maintainable, the model data should be defined as a flat, static JSON array or JavaScript object within the frontend repository.

| Field | Data Type | Implementation Logic |
| --- | --- | --- |
| `id` | String | Unique identifier for React list keys. |
| `title` | String | Display name of the 3D model. |
| `thumbnailUrl` | String | Path to a static preview image (hosted locally or via CDN). |
| `isProprietary` | Boolean | **Crucial:** Determines the routing behavior of the component. |
| `externalLink` | String | Used if `isProprietary` is `false`. The full URL to the third-party site. |
| `storefrontSlug` | String | Used if `isProprietary` is `true`. The specific endpoint ID for the Node backend. |

### 3. UI/UX & Routing Logic

The component must implement a strict fork in navigation logic based on the `isProprietary` flag.

* **The UI Grid:** Render the data schema using a responsive CSS grid of interactive model cards.
* **Third-Party Routing:** If `isProprietary` is `false`, clicking the card opens the `externalLink` in a new browser tab (`target="_blank"`, `rel="noopener noreferrer"`).
* 
**Storefront Handoff:** If `isProprietary` is `true`, clicking the card executes a hard window navigation (`window.location.href = 'https://store.panel-site.com/model/' + storefrontSlug`).


* 
**Zero-UI Checkout:** This hard navigation deliberately destroys the React Virtual DOM session. It hands the user over to the Node.js server, which immediately serves the HTMX shell, Google `<model-viewer>`, and Stripe checkout flow without any React interference.



### 4. Implementation Prompt for Coding LLM

**Task:** Implement the 3D Printing Model Catalog page for the existing Vanilla JS React application based on the architecture above.

**Coding Standards:**

* Create a clean, isolated array of objects to serve as the catalog manifest.
* Do not implement `react-three-fiber` or any 3D rendering in this component. Utilize static images for the thumbnails to keep the main presentation site lightweight.


* Implement standard React `onClick` handlers that explicitly evaluate the `isProprietary` boolean to determine the correct routing path.
* Ensure the proprietary routing bypasses `react-router-dom` (using standard `window.location`) to force a complete browser navigation to the storefront subdomain.

## Architectural Specification: 3D Asset Optimization & Web Viewer Pipeline

**Target Framework:** Google `<model-viewer>` (Injected via HTMX/Node.js)
**Asset Formats:** `.glb` (Web Display) | `.stl` / `.obj` (Secure Delivery)
**Optimization Tools:** Blender (Decimate Modifier) | Draco Mesh Compression

### 1. The Asset Preparation Pipeline (Manual or Scripted)

Before a model is uploaded to your storage bucket, it must go through an optimization pipeline to create the web-safe proxy.

* **Step 1: Import & Clean:** Import the high-resolution STL into Blender.
* **Step 2: Decimation:** Apply a "Decimate" modifier set to "Collapse." Lower the ratio until the triangle count drops below 100,000 (ideally between 10k-50k) while maintaining the recognizable silhouette of the prop or part.
* **Step 3: Material Assignment (Optional):** Assign a basic Principled BSDF material. Web viewers can render shiny plastics or metallic sheens, which makes the product look much better than a flat gray STL.
* **Step 4: GLB Export:** Export the decimated mesh as a `.glb` file. Ensure "Include Custom Properties" is unchecked to save space.
* **Step 5: Draco Compression:** Use the open-source `gltf-pipeline` CLI tool (or Blender's built-in Draco export option) to compress the mesh data. This often reduces file size by an additional 50-70%.

### 2. File Storage Architecture

Your storage bucket (e.g., S3, Supabase) must separate the preview assets from the purchasable assets.

| Asset Type | Format | Storage Location | Access Level |
| --- | --- | --- | --- |
| **Web Proxy** | `.glb` | `/public/models/preview/` | Public Read |
| **Production Model** | `.stl` / `.obj` | `/private/models/source/` | Strictly Private (Requires Presigned URL) |

### 3. Implementation Prompt for Coding LLM

**Task:** Implement the Google `<model-viewer>` HTML block within the Node.js/HTMX storefront template.

**Implementation Specifications:**

* **Source Binding:** The `src` attribute must point to the public `.glb` proxy model URL, not the STL.
* **Performance Attributes:** Include the `poster` attribute pointing to a static WEBP thumbnail. This ensures the page loads instantly, and the heavy 3D WebGL context only initializes when the user clicks to interact.
* **Control Flags:** Enable `camera-controls` to allow panning/zooming, and `auto-rotate` to provide a dynamic, premium feel upon load.
* **Mobile AR (Optional):** Include `ar` and `ar-modes="webxr scene-viewer quick-look"` to allow users to view the 3D model in their physical space using their phone camera.

---

Do you plan to process these files manually in Blender before uploading them to the store, or would you eventually want to explore scripting this decimation pipeline on your server so it happens automatically when you upload a new STL?
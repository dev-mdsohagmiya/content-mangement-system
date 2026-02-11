# 🛠 Backend Content Management System (CMS) Requirements

This guide explains how to build the backend API for our website's inline editing system. It’s designed to be simple, clean, and easy to implement.

---

## 💡 Core Concept
We store content (text, images, links) using a simple **3-key identification system**:
1. **Page**: The name of the page (e.g., `home`, `about-us`).
2. **GroupId**: The id of the section (e.g., `hero`, `total-study-solutions`).
3. **Key**: The name of the specific field (e.g., `title`, `description`, `image_url`).

---

## 📡 API Endpoints

### 1. Fetch Page Content
Used to load all editable content for a specific page.

*   **Endpoint:** `GET /content/pages/{page}`
*   **Method:** `GET`
*   **Logic:** Return an array of all records where the `page` field matches the requested page name.

---

### 2. Save/Update Content (Upsert)
Used when someone clicks "Save" after editing a section.

*   **Endpoint:** `POST /content/bulk`
*   **Method:** `POST`
*   **Payload Example:**
    ```json
    {
      "page": "home",
      "groupId": "hero",
      "contents": [
        { "key": "title", "content": "Welcome to our site", "type": "text" },
        { "key": "image", "content": "https://link.to/image.jpg", "type": "image" }
      ]
    }
    ```
*   **Logic:** For each item in the `contents` list:
    *   If a record with the same **Page + GroupId + Key** exists → **Update it**.
    *   If it doesn't exist → **Create a new one**.

---

### 3. Bulk Delete
Used when removing dynamic items (like a card or an FAQ item).

*   **Endpoint:** `POST /content/bulk-delete`
*   **Method:** `POST`
*   **Payload Example:**
    ```json
    {
      "page": "home",
      "groupId": "total-study-solutions-item-2",
      "keys": ["title", "description", "icon"]
    }
    ```
*   **Logic:** Delete all records matching the `page` and `groupId` where the `key` is present in the `keys` array.

---

### 4. Media Upload (We have  already this you can ignore right now)
Used for uploading images or files.

*   **Endpoint:** `POST /media/upload`
*   **Method:** `POST`
*   **Payload:** `multipart/form-data` (file)
*   **Logic:**
    1. Upload the file to your storage (S3, Cloudinary, Local, etc.).
    2. Save the metadata if needed.
    3. **Return the public URL** so the frontend can save it as content.

---

## 🎨 Convention for Dynamic Items
For sections like "Cards" or "Lists" where users can add multiple items, the frontend uses a specific naming rule for the `groupId`:

*   **Rule:** `{section-id}-item-{index}`
*   **Examples:** 
    *   `total-study-solutions-item-0`
    *   `total-study-solutions-item-1`

**Note:** The backend treats these just like any other group. No special logic is needed beyond the standard save/delete endpoints.

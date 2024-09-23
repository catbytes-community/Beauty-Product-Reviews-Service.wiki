# 1. Posting a Review (PHASE 1)

### Database Schema

**User:**
- `id`
- `email`
- `name`

**Product:**
- `id`
- `name`
- `brand`
- `category`
- `imageUrl`
- `averageRating`

**Category:**
- `id`
- `name`
- `parent`
- `subCategories`

**Review:**
- `id`
- `userId`
- `productId`
- `headline`
- `description`
- `rate`
- `createdAt`

### API Endpoints
- `GET /product/categories`
- `POST /user/register`
- `POST /reviews`: Submit a new review.
- **TODO:** Dynamic product proposal 
- `POST /products`: Add a new product.

---

# 2. Review List Overview (PHASE 1)

### ReviewResultDTO:
- `imagePreview`
- `productName`
- `headline`
- `shortDescription`
- `authorName`
- `rating`
- `createdAt`

### ReviewResultListDTO:
- `results`
- `currentPage`
- `totalCount`

### API Endpoints
- `GET /reviews`: Retrieve a paginated list of reviews.

### Request Parameters:
- `page`: Page number (default: 0)
- `size`: Page size (default: 10)
- `sort`: Sorting field (options: rating, productName, date)
- `order`: Sorting direction (options: asc, desc)
- `category`: Filter by category (optional)
- `rating`: Filter by rating stars (optional)
- `email`: Filter by user email (optional)
- `search`: Search by product name (optional)

### Implementation:
- **Entities**
- **Repositories**
- **Review Specifications for Filtering**
- **Review Service**
- **Review Controller**
- **ReviewDTO**

---

# 3. Detailed Review Overview (PHASE 1)

### ReviewDTO
- **TODO:** Show reviews list by a certain product (PHASE 2)

### API Endpoints
- `GET /reviews/{id}`: Retrieve full details of a specific review.

### Implementation:
- **Entities** (The entity classes remain the same as defined previously.)
- **Repositories** (The repository interfaces remain the same as defined previously.)
- **Review Service**
- **Review Controller**
- **ReviewDTO**
- **Exception Handling**
- **TODO:** Exception messaging

---

# 4. Editing and Deleting Reviews (PHASE 2)

### API Endpoints
- `POST /reviews/{id}/edit-request`: Request to edit a review.
- `POST /reviews/{id}/delete-request`: Request to delete a review.
- `GET /reviews/{id}/edit-confirmation`: Confirm and process the review edit.
- `GET /reviews/{id}/delete-confirmation`: Confirm and process the review deletion.

### Implementation:
- **Entities** (The entity classes remain the same as defined previously.)
- **Repositories** (The repository interfaces remain the same as defined previously.)
- **Email Service** (We'll use a service to send email confirmations.)
- **Review Service**
- **Review Controller**
- **ReviewEditRequest DTO**

---

# 5. Rating System (PHASE 1)

- Calculate the average rating of a product each time a review is changed.

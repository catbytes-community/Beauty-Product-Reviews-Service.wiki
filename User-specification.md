# User Specification for Product Reviews API
A user requirement specification (URS) is a document that outlines a system's requirements from the end user's perspective. It serves as a formal document that captures and defines what users expect from a system, product, or service.

## Overview
The Product Reviews API allows visitors to add reviews for beauty products, view a list of existing reviews, and access detailed information about each review. The system will also support sorting and filtering of reviews to enhance user experience.

## Key Features
1. [Posting a Review (PHASE 1)](#posting-a-review-phase-1)
2. [Review List Overview (PHASE 1)](#review-list-overview-phase-1)
3. [Detailed Review Overview (PHASE 1)](#detailed-review-overview-phase-1)
4. [Editing and Deleting Reviews (PHASE 2)](#editing-and-deleting-reviews-phase-2)
5. [Rating System (PHASE 1)](#rating-system-phase-1)

## 1. Posting a Review (PHASE 1)

### Requirements
- **Access**: Any visitor can add a product review.
- **Form Fields**:
  - **User Information**: Email, Name
  - **Product Information**: Name, Image, Brand, Categories, Rating (1 to 5 stars)
  - **Review Information**: Description
- **Email Confirmation**: Users must confirm their email before the review is posted (to be implemented in Phase 2).

### Workflow
1. Visitor fills out the review form with the required information.
2. The system normalizes the product name and checks for duplicates.
3. If the product already exists, the system prompts the user to select the existing product or confirm the new entry.
4. User submits the review.
5. The review is saved and marked as pending until email confirmation is completed (Phase 2).

## 2. Review List Overview (PHASE 1)

### Requirements
- **Pagination**: Return a paginated list of reviews with options for 10, 20, or 50 reviews per page.
- **Fields**:
  - Image Preview
  - Product Name
  - Short Description
  - Author Name
  - Rating (stars)
- **Sorting**:
  - By Rating
  - By Product Name
  - By Date
- **Filtering**:
  - By Category
  - By Rating Stars (1-5)
  - By User Email
- **Search**: Search reviews by product name.

### Workflow
1. User accesses the review list endpoint.
2. The system returns a paginated list of reviews based on the requested page size.
3. Users can sort the reviews by rating, product name, or date.
4. Users can filter the reviews by category, rating stars, product id.
5. Users can search for reviews by entering a product name.
6. Users can search for reviews by entering user email.

## 3. Detailed Review Overview (PHASE 1)

### Requirements
- Provide full review information, including all fields from the review form.

### Workflow
1. User selects a review from the list.
2. The system retrieves and displays the full review details, including user info (email, name), product info (name, image, brand, categories), and review info (description, rating).

## 4. Editing and Deleting Reviews (PHASE 2)

### Requirements
- **Editing**: Allow users to edit their reviews via email confirmation.
  - Upon request to edit a review, send a confirmation link to the user's email.
- **Deleting**: Allow users to delete their reviews via email confirmation.
  - Upon request to delete a review, send a confirmation link to the user's email.

### Workflow for Editing
1. User requests to edit their review.
2. The system sends a confirmation link to the user's email.
3. User clicks the confirmation link, which leads to a form to edit the review.
4. User updates the review fields and submits the form.
5. The system saves the updated review and reflects the changes in the review list and detailed overview.

### Workflow for Deleting
1. User requests to delete their review.
2. The system sends a confirmation link to the user's email.
3. User clicks the confirmation link, confirming the deletion.
4. The system removes the review from the database and updates the review list.

## 5. Rating System (PHASE 1)

### Requirements
- Allow users to rate products with a rating from 1 to 5 stars.
- Display the average rating for each product based on all reviews.
- Use a star-based visual representation for ratings.

### Workflow
1. When submitting a review, users select a rating from 1 to 5 stars.
2. The system calculates the average rating for the product based on all submitted reviews.
3. The average rating is displayed in the review list and detailed review overview.

## Summary
This specification outlines the essential features and workflows for the Product Reviews API. It provides a clear structure for managing product reviews, ensuring data consistency, and enhancing user experience through sorting, filtering, and detailed review views. Email-based confirmation is used for editing and deleting reviews to ensure security and authenticity. The addition of a product list with filtering by categories enhances user interaction by making it easier to find and review specific products.

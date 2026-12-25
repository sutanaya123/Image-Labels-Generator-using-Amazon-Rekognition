# Image-Labels-Generator-using-Amazon-Rekognition
A Python and AWS project that analyzes images stored in Amazon S3 using Amazon Rekognition to automatically detect objects, print their confidence scores, and display the image with labeled bounding boxes using Matplotlib.


## Project Architecture

### Image Labels Generator Architecture
<img width="610" height="334" alt="rekognition_architecture" src="https://github.com/user-attachments/assets/6e9c3400-ff4f-4bc0-8e49-a476d72be29b" />



### How It Works
1. Upload a sample image (`example_image.png`) to an **Amazon S3** bucket (`imagelabeler-using-amazon-rekognition-bucket`).
2. **AWS IAM** provides user authentication and permissions for the **AWS CLI** / `boto3` SDK.
3. The Python script (`image_labeler.py`) calls **Amazon Rekognition** (`detect_labels`) on the S3 image.
4. Rekognition returns the top detected labels, confidence scores, and bounding box coordinates.
5. The script prints the labels and confidence scores in the terminal and opens a **Matplotlib** window displaying the image with red bounding boxes around each detected instance.

---

## Services & Libraries Used

| Service / Library | Purpose |
| :--- | :--- |
| **Amazon S3** | Stores the input image (`example_image.png`) |
| **Amazon Rekognition** | Analyzes the image and detects labels, confidence scores, and bounding boxes |
| **AWS IAM & AWS CLI** | Authenticates local Python/boto3 requests to AWS |
| **Python (`boto3`, `matplotlib`, `Pillow`)** | Calls AWS APIs, loads the image from S3, and plots bounding boxes |

---

## Project Structure

```text
Image Labels Generator using Amazon Rekognition/
├── example_image.png
├── image_labeler.py
├── requirements.txt
├── rekognition_architecture.png
├── output_result.png
└── README.md
```

---

## Step-by-Step Setup

### 1. Create an S3 Bucket & Upload the Image
1. Open the **Amazon S3** console and create a bucket (e.g., `imagelabeler-using-amazon-rekognition-bucket`).
2. Upload `example_image.png` to the bucket.

### 2. Configure AWS CLI / Credentials
1. Install the [AWS CLI](https://aws.amazon.com/cli/) and run:
   ```powershell
   aws configure
   ```
2. Enter your IAM **Access Key ID**, **Secret Access Key**, and **Default region name** (matching your S3 bucket's region, e.g., `ap-southeast-2`).
   > Ensure your IAM user has permissions for **Amazon S3** and **Amazon Rekognition** (e.g., `AmazonS3ReadOnlyAccess` and `AmazonRekognitionReadOnlyAccess`).

### 3. Install Python Dependencies
From the project folder, install the packages listed in `requirements.txt` (`matplotlib` and `boto3`):

```powershell
pip install -r requirements.txt
```

### 4. Update & Run `image_labeler.py`
Ensure `photo`, `bucket`, and `region_name` in `image_labeler.py` match your S3 image name, bucket name, and AWS region:

```python
client = boto3.client('rekognition', region_name='ap-southeast-2')
...
def main():
    photo = 'example_image.png'
    bucket = 'imagelabeler-using-amazon-rekognition-bucket'
    label_count = detect_labels(photo, bucket)
    print("Labels detected:", label_count)
```

Run the script:

```powershell
python image_labeler.py
```

---

## Sample Input & Output

### Input Image (`example_image.png`)
### Input Image
<img width="612" height="408" alt="example_image" src="https://github.com/user-attachments/assets/22c76314-c82c-488c-bbdf-599cde2a5597" />


### Detected Labels & Bounding Boxes Output
### Detected Labels Output
<img width="856" height="458" alt="output_result" src="https://github.com/user-attachments/assets/0854edc8-5f4e-4b93-bcd5-2030892d7fba" />


---

## Cleanup

To avoid any unnecessary AWS charges:
1. Empty and delete the S3 bucket (`imagelabeler-using-amazon-rekognition-bucket`).
2. Deactivate and delete the temporary IAM Access Key if no longer needed.

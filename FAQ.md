# What is ai-dat?

ai-dat **is** a cookiecutter "boilerplate" designed for structuring AI projects using Machine Learning, Poetry, FastAPI, Docker, and Pytests. It makes projects more standardized, which offers a better developer experience and speeds up deployment. It **is not** a "plug and play" project, but rather a solid foundation of best practices and is open to "bring your own code".

# How do I install the required tools for ai-dat?

    Python: Ensure you have Python 3.11.0 installed.
    Cookiecutter: Install it using pip install cookiecutter.
    Poetry: Install it as your Python package manager.

> I'd recommend using global version managers like [asdf](https://asdf-vm.com/) or [pipx](https://pipx.pypa.io/latest/). These tools are not requirements for the python venv package of the API and can be used separate.

# How do I generate a new ai-dat project?

Run the following command to generate a new project using the ai-dat template:

cookiecutter gh:viniciusnvcosta/ai-dat

# How do I set up the development environment?

Create and activate a virtual environment:

    python -m venv venv
    source venv/bin/activate

or

    conda create -n venv python=3.11.9 pip=24.0.0
    conda activate venv

Install the dependencies:

    make install

# How do I run and the test it locally?

Use the following command to run and test the application:

    make run

You can checkout the API docs on:

    Swagger Documentation: http://localhost:8080/docs
    Redocs Documentation: http://localhost:8080/redoc

To run automated tests with pytest, run:

    make test

# How do I deploy the application?

To build a docker app and start it, run:

    make deploy

# How do I deploy the inference service to the cloud?

Two common options for containerized app deployments on cloud:

1. GCP (Google Cloud Platform)

    * Authenticate: Install gcloud CLI, run gcloud auth login, and set the project with gcloud config set project <PROJECT_ID>.

    * Enable APIs: Enable Cloud Run API, Cloud Build API, and IAM API.

    * Deploy: create a `cloudbuild.yaml` file to build the image, push it to GCR and deploy the container on Cloud Run. \
      Then, run `gcloud builds submit --region=BUILD_REGION`

    * Clean up: Delete Cloud Run and Docker images in GCR.

    > Read more [here](https://cloud.google.com/build/docs/deploying-builds/deploy-cloud-run)

2. AWS (Amazon Web Services)

    * Authenticate: Install awscli and sam-cli, then configure using aws configure.

    * Deploy: Run sam build followed by sam deploy --guided.

    > Read more [here](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-image-repositories.html)

# How can I update the machine learning model?

Update the `/predict` endpoint by changing the arguments to the `get_prediction` method and the modules called by it in `app/api/routes/predictor.py`.
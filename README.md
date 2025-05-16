# Docker Hub Mirror

This repository mirrors Docker Hub images to GitHub Container Registry for use in restricted environments where Zscaler blocks Docker Hub access.

## Available Mirrored Images

| Original Image                                                                        | Mirrored Image                                                                                         | Last Updated |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | ------------ |
| cypress/included:latest                                                               | ghcr.io/thiernoc/cypress_included:latest                                                               | 2025-05-16   |
| cypress/browsers:latest                                                               | ghcr.io/thiernoc/cypress_browsers:latest                                                               | 2025-05-16   |
| cypress/included:13.6.1                                                               | ghcr.io/thiernoc/cypress_included:13.6.1                                                               | 2025-05-16   |
| cypress/browsers:node-18.16.1-chrome-114.0.5735.133-1-ff-114.0.2-edge-114.0.1823.51-1 | ghcr.io/thiernoc/cypress_browsers:node-18.16.1-chrome-114.0.5735.133-1-ff-114.0.2-edge-114.0.1823.51-1 | 2025-05-16   |
| ubuntu:latest                                                                         | ghcr.io/thiernoc/ubuntu:latest                                                                         | 2025-05-16   |
| ubuntu:22.04                                                                          | ghcr.io/thiernoc/ubuntu:22.04                                                                          | 2025-05-16   |

## How to Use

1. Authenticate with GitHub Container Registry

   ```bash
   echo $MY_PAT | docker login ghcr.io -u thiernoc --password-stdin
   ```

2. Pull the mirrored image

   ```bash
   docker pull ghcr.io/thiernoc/$MirroredImage
   ```

3. Use it like normal image
   ```bash
   docker run --rm -it ghcr.io/thiernoc/$MirroredImage
   ```

## Adding New Images Manually

To add a new image to the mirror:

1. Go to Actions tab
2. Select "Mirror Docker Hub Images"
3. Click "Run workflow"
4. Enter the image name and tag
5. Click "Run workflow"
6. Update README documentation

## Automated Image Library

Includes an automated workflow that maintains some Docker images

### Workflow Details:

- Schedule: Runs weekly on Sundays to keep images fresh
- Manual Trigger: Can be triggered from the Actions tab any time

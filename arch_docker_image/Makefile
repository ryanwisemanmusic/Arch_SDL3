IMAGE_NAME = my-arch-image
CONTAINER_NAME = my-arch-container
PLATFORM = linux/amd64
DOCKERFILE = Dockerfile

.PHONY: build run clean

build: 
	docker build -t $(IMAGE_NAME) . --platform $(PLATFORM) --no-cache

run: 
	docker run -it --rm --platform $(PLATFORM) --name $(CONTAINER_NAME) $(IMAGE_NAME)

clean:
	docker rm -f $(CONTAINER_NAME) 2>/dev/null || true
	docker rmi $(IMAGE_NAME) 2>/dev/null || true

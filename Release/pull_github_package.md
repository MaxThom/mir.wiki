echo "<token>" | docker login ghcr.io -u maxthom --password-stdin

kubectl create secret docker-registry "github-mir-package" \
    --docker-server=ghcr.io \
    --docker-username="maxthom" \
    --docker-password="" \
    --namespace="" \
    --dry-run=client -o yaml

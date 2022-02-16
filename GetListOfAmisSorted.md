Describe GetListOfAmisSorted here.

All:

```
aws ec2 describe-images --owners 099720109477 --filters "Name=name,Values=ubuntu/images/ubuntu-xenial*" "Name=architecture,Values=x86_64" --query 'sort_by(Images,&CreationDate)[*].[ImageId,Name,CreationDate]' --output json
```

Last:
```
aws ec2 describe-images --owners 099720109477 --filters "Name=name,Values=ubuntu/images/ubuntu-xenial*" "Name=architecture,Values=x86_64" --query 'sort_by(Images,&CreationDate)[-1:].[ImageId,Name,CreationDate]' --output json
```

## Terraform Root Module과 Child Module의 변수 관리

### 1. 디렉터리 구조

```text
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
└── modules/
    ├── vpc/
    │   ├── main.tf
    │   ├── variables.tf
    │   └── outputs.tf
    └── ec2/
        ├── main.tf
        ├── variables.tf
        └── outputs.tf
```

- **Root Module**: Terraform을 실행하는 최상위 모듈로, 전체 인프라 구성 및 모듈 간 연결을 담당한다.
- **Child Module**: Root Module 또는 다른 모듈에서 호출하는 모듈로, 재사용 가능한 리소스 구성을 담당한다.

<br>

### 2. Root Module과 Child Module의 variables.tf 차이

| 구분 | Root Module | Child Module |
| --- | --- | --- |
| `main.tf` | 모듈 호출, 모듈 간 연결 및 리소스 정의 | 리소스 정의 및 다른 모듈 호출 |
| `variables.tf` | 외부에서 전달받을 입력 변수 선언 | 호출하는 상위 모듈에서 전달받을 입력 변수 선언 |
| `outputs.tf` | 외부에 노출할 결과 정의 | 상위 모듈에 반환할 결과 정의 |
| `terraform.tfvars` | 실제 입력 변수 값 설정 | 상위 모듈에서 호출될 때 자동으로 읽히지 않음 |

각 모듈의 변수는 독립적인 범위(Scope)를 가진다. Root Module에 선언한 변수를 Child Module에서 자동으로 참조할 수 없으며, `module` 블록의 인자를 통해 명시적으로 전달해야 한다.

참고로 `main.tf`, `variables.tf`, `outputs.tf`는 관례적인 파일명이다. Terraform은 같은 모듈 디렉터리의 `.tf` 파일들을 하나의 구성으로 처리하므로 파일명 자체가 기능이나 실행 순서를 결정하지는 않는다.

<br>

### 3. 변수 전달 흐름

```text
terraform.tfvars
    │ 실제 입력값 설정
    ▼
Root Module / variables.tf
    │ 외부 입력 변수 선언
    ▼
Root Module / main.tf
    │ module 블록을 통해 변수 전달
    ▼
Child Module / variables.tf
    │ 상위 모듈의 입력 변수 선언
    ▼
Child Module / main.tf
      전달받은 변수로 리소스 구성
```

<br>

### 4. 코드 예시

#### 4.1. terraform/terraform.tfvars

실제 인프라 구성에 사용할 값을 정의한다.

```hcl
vpc_cidr    = "10.0.0.0/16"
environment = "dev"
```

#### 4.2. terraform/variables.tf

Root Module에서 사용할 입력 변수를 선언한다.

```hcl
variable "vpc_cidr" {
  description = "VPC CIDR Block"
  type        = string
}

variable "environment" {
  description = "Deployment Environment"
  type        = string
}
```

#### 4.3. terraform/main.tf

Root Module의 변수를 Child Module로 전달한다.

```hcl
module "vpc" {
  source = "./modules/vpc"

  cidr_block  = var.vpc_cidr
  environment = var.environment
}
```

- `cidr_block`: Child Module의 입력 변수 이름
- `var.vpc_cidr`: Root Module에 선언된 변수 참조

Root Module과 Child Module의 변수 이름이 반드시 동일할 필요는 없다.

#### 4.4. terraform/modules/vpc/variables.tf

Child Module에서 전달받을 변수를 선언한다.

```hcl
variable "cidr_block" {
  type = string
}

variable "environment" {
  type = string
}
```

#### 4.5. terraform/modules/vpc/main.tf

전달받은 변수를 사용하여 실제 리소스를 생성한다.

```hcl
resource "aws_vpc" "main" {
  cidr_block = var.cidr_block

  tags = {
    Name = "${var.environment}-vpc"
  }
}
```

#### 4.6. terraform/modules/vpc/outputs.tf

생성된 VPC ID를 상위 모듈에 반환한다.

```hcl
output "vpc_id" {
  value = aws_vpc.main.id
}
```

#### 4.7. terraform/outputs.tf

Child Module의 출력값을 Root Module에서 참조하고 외부에 노출한다.

```hcl
output "vpc_id" {
  value = module.vpc.vpc_id
}
```

다른 모듈에 `vpc_id = module.vpc.vpc_id` 형태로 값을 전달할 수도 있다.

<br>

### 5. Root Module의 variables.tf는 반드시 필요한가?

필수는 아니다. Root Module의 `main.tf`에서 값을 직접 전달할 수도 있다.

```hcl
module "vpc" {
  source = "./modules/vpc"

  cidr_block  = "10.0.0.0/16"
  environment = "dev"
}
```

이 경우 해당 값에 대한 Root Module의 입력 변수 선언은 필요하지 않다. 다만 Child Module은 전달받는 입력 변수를 선언해야 한다.

환경별로 달라지거나 외부에서 변경할 필요가 있는 값은 Root Module의 입력 변수로 분리하는 것이 좋다. 고정된 내부 값까지 반드시 입력 변수로 선언할 필요는 없으며, 필요에 따라 `locals`를 사용할 수 있다.

<br>

### 6. 환경별 변수 관리

```text
terraform/
├── main.tf
├── variables.tf
├── outputs.tf
├── environments/
│   ├── dev.tfvars
│   ├── stg.tfvars
│   └── prod.tfvars
└── modules/
    ├── vpc/
    └── ec2/
```

환경별 `.tfvars` 파일을 구성하여 동일한 Terraform 코드를 재사용할 수 있다.

```hcl
# environments/dev.tfvars
vpc_cidr    = "10.0.0.0/16"
environment = "dev"
```

```hcl
# environments/prod.tfvars
vpc_cidr    = "10.10.0.0/16"
environment = "prod"
```

```bash
# 개발 환경 계획 확인
terraform plan -var-file="environments/dev.tfvars"

# 운영 환경 계획 확인
terraform plan -var-file="environments/prod.tfvars"
```

> **주의:** 위 명령은 환경별 변수 지정 방법을 보여주는 예시이다. `.tfvars` 파일만 구분한다고 Terraform State가 분리되는 것은 아니다. 실제 환경별 계획 및 배포 전에는 별도 Root Module/Backend, 환경별 State Key 또는 Workspace 등 적절한 방식으로 State를 분리해야 한다. 그렇지 않으면 다른 환경의 리소스를 변경하거나 삭제할 수 있다.

환경별 State 구성이 올바른지 확인한 후 `terraform apply -var-file=...`로 적용한다.

<br>

### 7. 정리

- Root Module의 `variables.tf`는 Terraform 실행 시 외부에서 전달받는 입력 변수의 인터페이스이다.
- Child Module의 `variables.tf`는 해당 모듈을 호출하는 상위 모듈과의 입력 인터페이스이다.
- `terraform.tfvars`는 실제 변수 값을 설정하며, 변수 선언과는 역할이 다르다.
- 모듈 간에는 `module` 블록으로 입력값을 전달하고 `outputs.tf`를 통해 결과를 반환한다.
- Root Module은 전체 인프라를 조립하고, Child Module은 독립적이고 재사용 가능한 인프라 구성 단위로 설계한다.
- 환경별 변수 관리와 State 관리는 별도로 고려해야 한다.

<br>

### References

#### Terraform Module
- [Modules Overview](https://developer.hashicorp.com/terraform/language/modules)
- [Standard Module Structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
- [Module Configuration](https://developer.hashicorp.com/terraform/language/modules/configuration)
- [Module Creation - Recommended Pattern](https://developer.hashicorp.com/terraform/tutorials/modules/pattern-module-creation)

#### Variables & Outputs
- [Input Variables](https://developer.hashicorp.com/terraform/language/values/variables)
- [Output Values](https://developer.hashicorp.com/terraform/language/values/outputs)
- [Manage Values in Modules](https://developer.hashicorp.com/terraform/language/values)
- [References to Values](https://developer.hashicorp.com/terraform/language/expressions/references)

#### Configuration & Best Practices
- [Files and Configuration Structure](https://developer.hashicorp.com/terraform/language/files)
- [Terraform Style Guide](https://developer.hashicorp.com/terraform/language/style)
- [Refactor Monolithic Terraform Configuration](https://developer.hashicorp.com/terraform/tutorials/modules/organize-configuration)

#### State Management
- [Terraform State](https://developer.hashicorp.com/terraform/language/state)
- [State Workspaces](https://developer.hashicorp.com/terraform/language/state/workspaces)

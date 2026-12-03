# AI Persona System

[AI Persona System](https://github.com/aws-samples/sample-ai-persona) is a sample implementation powered by Amazon Bedrock that builds AI personas and generates insights for product planning and marketing strategy through discussions, interviews, and surveys among those personas.

## Key Features

### 🎙️ Interview

Discover insights through discussions and conversations with AI personas.

- **Persona Generation**: Automatically generate AI personas from diverse data (interviews, reports, reviews, purchase data) plus natural language instructions
- **Persona Management**: Edit/delete personas, long-term memory (AgentCore Memory), knowledge and external data management
- **Discussion Modes**: Quick discussion (3-5 min), deep discussion (5-15 min), and real-time interview
- **Discussion Results**: Insight review with confidence scores, custom categories, past discussion search, report generation

### 📊 Survey

Conduct large-scale surveys with up to 10,000 AI personas.

- **Persona Data Setup**: Upload open datasets or proprietary customer data (CSV)
- **Template Management**: Create multiple-choice, free-text, and scale-rating questions with image attachments
- **Survey Launch**: Persona data source selection, attribute filters, sample size, survey job start
- **Results**: CSV download, visual analysis (bar charts), AI insight reports

## Target Use Cases

- **Product Planning**: Validate new product ideas through discussions with AI personas
- **Marketing Strategy**: Simulate target customer reactions
- **Customer Research**: Streamline market research through large-scale surveys

## Deploy to AWS

You can deploy using the button below. Please click after logging into AWS. This deploys AI Persona System v1.0.0 or later.

<div class="solution-card__actions">
  <div class="solution-card__deployment">
    <select class="region-selector">
      <option value="ap-northeast-1">Tokyo</option>
      <option value="us-east-1">Virginia</option>
    </select>
    <a href="https://ap-northeast-1.console.aws.amazon.com/cloudformation/home#/stacks/create/review?stackName=AIPersonaDeploymentStack&templateURL=https://aws-ml-jp.s3.ap-northeast-1.amazonaws.com/asset-deployments/AIPersonaDeploymentStack.yaml" class="deployment-button md-button" target="_blank">
      <i class="fa-solid fa-rocket"></i>　Deploy
    </a>
  </div>
</div>

The WAF stack for CloudFront is always created in us-east-1, regardless of the Region parameter.

### Parameters

The following parameters can be configured during deployment.

* **NotificationEmailAddress**
    * Email address to receive deployment start/completion notifications
    * The initial admin user (`role:admin`) is created with this address, and Amazon Cognito sends a temporary password to it
* **Region** (default: ap-northeast-1)
    * Deployment region (ap-northeast-1, us-east-1)
* **InferenceScope** (default: global)
    * Amazon Bedrock inference scope. `global` uses global inference profiles; `jp` uses only the domestic (Tokyo and Osaka) inference profiles
    * `jp` can be selected only when Region is ap-northeast-1
* **EnableWaf** (default: true)
    * Enable AWS WAF on CloudFront (rate limiting and managed rules)
    * When AllowedIpAddresses is specified, WAF is enabled regardless of this value
* **AllowedIpAddresses**
    * Allowed IPv4 CIDR ranges for access restriction (comma separated, e.g. 203.0.113.0/24,198.51.100.1/32)
* **AllowVpcBpaExclusion** (default: false)
    * Only matters when VPC Block Public Access (BPA) is on in the account
    * `true` excludes the internal ALB subnets from BPA (required for the CloudFront VPC origin). These subnets have no route to an internet gateway, and the ALB accepts connections only from CloudFront
    * With `false`, deploying to an account with BPA on stops before any AWS resource is created, and the reason is sent by email
* **Version** (default: main)
    * Git branch, tag, or commit to deploy (v1.0.0 or later, e.g. main, v1.0.0)

!!! warning "Security Note"

    For production use, restrict accessible IP addresses with `AllowedIpAddresses`.

    Without IP restriction, the application is deployed with public access. Self-signup is not available, so signing in requires a user created by an administrator in Amazon Cognito.

## Post-Deployment Setup

### First Sign-in

1. Open the application URL in the deployment completion email
2. Sign in with NotificationEmailAddress and the temporary password sent by Amazon Cognito, then set a new password

### User Management

User permissions are determined by Amazon Cognito groups.

| Group | Meaning |
|---|---|
| `role:admin` | Administrator. Can handle all data and settings |
| `role:member` | Regular user. Can handle their own data and data shared with them |

1. Open the user management console URL in the deployment completion email
2. Create a user ("Send an email invitation", with the email address as both user name and email) and add it to the `role:admin` or `role:member` group
3. A user in neither group sees a "no permission yet" screen after signing in

See [User, role, and group management](https://github.com/aws-samples/sample-ai-persona/blob/main/docs/user_management.md) (Japanese) for details.

### Deleting the Environment

Resources that hold data, such as DynamoDB, S3, and Cognito, are retained when the stacks are deleted. See [Deleting the environment](https://github.com/aws-samples/sample-ai-persona/blob/main/cdk/README.md#環境の削除) (Japanese) for the steps.

## More Information

For detailed technical information and development guides, please refer to the [GitHub repository](https://github.com/aws-samples/sample-ai-persona).

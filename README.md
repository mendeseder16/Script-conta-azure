# Script-conta-azure

abaixo está um roteiro passo a passo para o LAB: criar conta no Azure, configurar recursos para Machine Learning, treinar um modelo simples com Azure Machine Learning e implantar um endpoint para inferência. Incluo opções tanto pelo Portal quanto por Azure CLI + Python (azure-ai-ml). O roteiro supõe acesso à internet, um navegador e uma máquina com Python (opcionalmente). Tempo estimado: 90–150 minutos (dependendo do nível do público).

Sumário rápido
- Parte A — Preparação e criação de conta Azure
- Parte B — Preparar ambiente (Portal e Azure CLI)
- Parte C — Provisionar recursos Azure necessários
- Parte D — Criar workspace Azure Machine Learning
- Parte E — Preparar dados e experimento de treino (ex.: classificação com sklearn)
- Parte F — Executar treino (local ou em compute do Azure)
- Parte G — Registrar modelo e criar endpoint de inferência
- Parte H — Testar inferência e limpeza de recursos
- Anexos: comandos Azure CLI, script Python de exemplo, dicas de custo e segurança

Parte A — Preparação e criação de conta Azure
1. Criar conta Microsoft / Azure
   - Acesse https://portal.azure.com.
   - Se você não tem conta, clique em "Create one" e siga o fluxo. Estudantes/novos usuários podem obter créditos gratuitos (verifique a oferta vigente).
2. Verificar/ativar assinatura
   - No Portal, clique no ícone da conta → "Subscriptions" e confirme que há uma assinatura ativa com créditos disponíveis.

Parte B — Preparar ambiente (Portal e Azure CLI)
Opção Portal (GUI)
- Use o Portal Azure para praticamente tudo — bom para iniciantes e demonstrações ao vivo.

Opção CLI + Python (recomendado para reprodutibilidade)
1. Instalar Azure CLI
   - Instruções: https://learn.microsoft.com/cli/azure/install-azure-cli
2. Login
   - Execute: az login
   - Se múltiplas subscrições: az account set --subscription "<SUBSCRIPTION_ID>"
3. Instalar pacote Azure ML para Python (azure-ai-ml)
   - Recomenda-se criar um venv/conda e instalar:
     - pip install azure-ai-ml azure-identity
4. (Opcional) Instalar extensão ML da CLI:
   - az extension add -n ml -y

Parte C — Provisionar recursos Azure
1. Escolher/ criar um Resource Group
   - Portal: Menu → Resource groups → Create
   - CLI: az group create --name rl-ml-lab --location eastus
2. Criar storage account (opcional, mas recomendado)
   - Portal: Storage accounts → Create
   - CLI: az storage account create --name rlmlabstorage$RANDOM --resource-group rl-ml-lab --sku Standard_LRS --location eastus
3. Criar conta Key Vault (opcional, para segredos)
   - Usar para armazenar chaves, connection strings.
4. Criar VNet/Subnet (opcional, para isolamento)
   - Só necessário para cenários corporativos.

Parte D — Criar Workspace Azure Machine Learning
Opção Portal
1. No Portal: criar recurso -> Buscar "Machine Learning" -> Create
2. Preencha:
   - Subscription, Resource group (rl-ml-lab), Workspace name (rl-ml-workspace)
   - Location (ex: East US)
   - Review + Create
3. Após criação, abra o recurso: você verá painel com Experiments, Compute, Assets (Models, Environments), Endpoints.

Opção CLI / SDK
1. Criar workspace via CLI/ARM/SDK:
   - az ml workspace create -w rl-ml-workspace -g rl-ml-lab --location eastus
2. No Python SDK (azure-ai-ml) você pode instanciar MLClient:
   - from azure.identity import DefaultAzureCredential
     from azure.ai.ml import MLClient
     client = MLClient(DefaultAzureCredential(), subscription_id, resource_group, workspace_name)

Parte E — Preparar dados e experimento de treino
Exemplo: Classificação Iris com scikit-learn (simples e rápido)
1. Estrutura do projeto (local)
   - lab/
     - train.py
     - score.py
     - requirements.txt
     - conda_env.yml (ou environment.yml)
     - data/ (opcional)
2. train.py (resumo)
   - Carregar dados (sklearn.datasets.load_iris)
   - Treinar um modelo (RandomForestClassifier)
   - Salvar modelo (joblib.dump(model, "outputs/model.joblib"))
   - Registrar métricas em stdout ou com SDK
3. score.py (serving)
   - Código que recebe requisição JSON e retorna predição usando joblib.load
4. requirements/conda
   - incluir scikit-learn, joblib, numpy, pandas, azure-ai-ml (se necessário)

Parte F — Executar treino
Opção 1 — Treinar localmente (rápido, debug)
1. pip install -r requirements.txt
2. python train.py
3. Verificar outputs/model.joblib

Opção 2 — Treinar no Azure Compute (recomendado para prática de nuvem)
1. Criar Compute Instance (para desenvolvimento interativo)
   - Portal: Machine Learning workspace → Compute → Compute instances → Create
2. Criar Compute Cluster (para jobs)
   - Portal: Compute → Compute clusters → Create
   - Defina VM size (Standard_DS3_v2 ou similar), min=0, max=2
3. Subir código e criar Job
   - CLI/SDK exemplo (azure-ai-ml):
     - Defina Environment (arquivo conda/requirements) e Job (command job)
     - Exemplo Python (simplificado):
       from azure.ai.ml import MLClient, command, Input, Output, Environment
       job = command(
         code="./",
         command="python train.py --data ${{inputs.data}}",
         environment=env,
         inputs={"data": Input(type="uri_folder", path="./data")},
         compute="cpu-cluster"
       )
       returned = ml_client.jobs.create_or_update(job)
4. Monitorar job no Portal → Experiments/Jobs

Parte G — Registrar modelo e criar endpoint de inferência
1. Registrar modelo
   - Ao final do job, registre o arquivo outputs/model.joblib como Model no workspace (pelo job output ou SDK):
     - model = ml_client.models.create_or_update(Model(name="iris-rf", path="..."))
2. Criar uma Environment/Container image
   - Defina conda_env.yml com dependências ou use env do job.
3. Implantar como endpoint gerenciado (Real-time)
Opção Portal:
   - Endpoints → Online endpoints → Create
   - Crie uma deployment apontando para a imagem/container que carrega model e score.py.
   - Defina escala (replicas, autoscale), CPU/GPU.
Opção CLI/SDK (azure-ai-ml):
   - Defina online endpoint e deployment via YAML ou SDK objects, por exemplo:
     from azure.ai.ml.entities import ManagedOnlineEndpoint, ManagedOnlineDeployment, Model, Environment
     endpoint = ManagedOnlineEndpoint(name="iris-endpoint")
     ml_client.begin_create_or_update(endpoint)
     deployment = ManagedOnlineDeployment(
       name="blue",
       endpoint_name="iris-endpoint",
       model=Model(path="azureml:iris-rf:1"),
       environment=env,
       code_configuration={"code": "./", "scoring_script": "score.py"},
       instance_type="Standard_F2s_v2",
       instance_count=1
     )
     ml_client.begin_create_or_update(deployment)
     ml_client.online_endpoints.invoke("iris-endpoint", request_payload)
4. Configurar autenticação (e.g., Azure AD token key, or set authentication key)
   - Pode habilitar auth keys for endpoint or use AAD roles.

Parte H — Testar inferência e limpeza de recursos
1. Testar com curl / requests
   - Obter chave (se usar key auth) ou token AAD
   - Fazer POST JSON para endpoint URL com entradas
2. Verificar latência, throughput, logs (Portal → Endpoints → Deployment → Logs)
3. Limpeza (importante para evitar cobranças)
   - Excluir endpoints, compute clusters, resource group quando terminar:
     - az group delete --name rl-ml-lab --yes --no-wait
   - Ou manual via Portal

Comandos úteis (resumo CLI)
- Login: az login
- Set subscription: az account set --subscription "<ID>"
- Create resource group: az group create -n rl-ml-lab -l eastus
- Create workspace: az ml workspace create -w rl-ml-workspace -g rl-ml-lab
- Create compute cluster: az ml compute create --name cpu-cluster --type amlcompute --min-instances 0 --max-instances 2 -w rl-ml-workspace -g rl-ml-lab
- Submit job (YAML): az ml job create -f job.yml -w rl-ml-workspace -g rl-ml-lab
- Create online endpoint (YAML): az ml online-endpoint create -f endpoint.yml

Exemplo mínimo de scripts (resumo)
- train.py: carrega Iris, treina RandomForest, salva outputs/model.joblib
- score.py: carrega model.joblib e recebe JSON { "data": [[...]] } para predict_proba/predict
- conda_env.yml: dependencies: python, scikit-learn, joblib, numpy, pandas, pip: - azure-ai-ml (opcional)

Dicas de custo e segurança
- Use instâncias pequenas para treino inicial (Standard_DS2_v2, Fsv2 family) e desligue/pausar clusters quando não usar.
- Habilite políticas de role-based access control (RBAC).
- Armazene segredos no Key Vault e não em código.
- Use VNet e private endpoints se quiser proteger dados sensíveis.
- Monitore gasto com alertas na subscription.

Exercícios práticos sugeridos para o LAB (60–90 min)
1. Criar workspace e compute cluster (15–20 min)
2. Executar treino local e depois subir job ao compute (25–35 min)
3. Registrar modelo e criar endpoint online (20–30 min)
4. Testar inferência e limpar recursos (10–15 min)

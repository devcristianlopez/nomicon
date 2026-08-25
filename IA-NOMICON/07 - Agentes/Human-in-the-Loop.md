---
full_name: Humano en el Bucle
slug: human-in-the-loop
category: agents
level: intermediate
tags:
  - hitl
  - human-in-the-loop
  - oversight
  - approval
  - responsible-ai
related_concepts:
  - AI Agent
  - Guardrails
  - AI Safety
  - Responsible AI
before:
  - AI Agent
after:
  - AI Safety
  - Responsible AI
created: 2025-08-25
updated: 2025-08-25
---

# Human-in-the-Loop — Humano en el Bucle

## Definición

**Human-in-the-Loop (HITL)**, o *Humano en el Bucle*, es un paradigma de diseño en [[AI Agent]] que incorpora supervisión, intervención y retroalimentación humana en el ciclo de toma de decisiones de un agente. En lugar de permitir que el agente actúe de forma completamente autónoma, HITL establece puntos de control donde un ser humano revisa, aprueba, corrige o guía las acciones del agente antes de que se ejecuten.

HITL reconoce que los agentes de IA, por más capaces que sean, pueden cometer errores, tener sesgos o enfrentar situaciones donde el juicio humano es esencial. No es una limitación del agente — es una capa de seguridad y calidad que hace al sistema más confiable y trustworthy.

## En palabras simples

Imagina un piloto automático en un avión. Puede volar solo en la mayoría de las situaciones, pero en momentos críticos — despegar, aterrizar, tormentas — el piloto humano toma el control. Human-in-the-Loop funciona igual: el agente hace la mayor parte del trabajo solo, pero en ciertos puntos clave, un humano revisa y aprueba antes de que el agente continúe. No es que el agente no sepa volar — es que hay situaciones donde la supervisión humana es necesaria por seguridad, calidad o ética.

## ¿Para qué sirve?

HITL es esencial en múltiples escenarios:

- **Acciones de alto impacto**: Cuando un agente va a ejecutar una acción irrevertible (enviar un email a clientes, eliminar datos, hacer un pago).
- **Cumplimiento regulatorio**: Industrias reguladas (finanzas, salud, legal) requieren supervisión humana por ley.
- **Calidad y precisión**: Verificar que las decisiones del agente son correctas antes de implementarlas.
- **Sesgos y ética**: Detectar y corregir posibles sesgos en las decisiones del agente.
- **Situaciones ambiguas**: Cuando el agente no tiene suficiente información para decidir con confianza.
- **Aprendizaje del sistema**: La retroalimentación humana mejora el comportamiento futuro del agente.
- **Construcción de confianza**: Los usuarios confían más en sistemas donde pueden supervisar y corregir.

## ¿Cómo funciona?

### Niveles de autonomía

HITL opera en un espectro de autonomía, donde el nivel de intervención humana varía según el caso de uso:

```
Autonomía total ◄──────────────────────────────► Control humano total

┌──────────┬──────────┬──────────┬──────────┬──────────┐
│ Nivel 0  │ Nivel 1  │ Nivel 2  │ Nivel 3  │ Nivel 4  │
│          │          │          │          │          │
│ Sin HITL │ Informar │ Aprobar  │ Ejecutar │ Solo     │
│          │          │          │ con hum. │ humano   │
│ Agente   │ Agente   │ Agente   │ Agente   │ Humano   │
│ decide   │ decide,  │ propone, │ ejecuta  │ hace     │
│ y actúa  │ humano   │ humano   │ bajo     │ todo     │
│ solo     │ ve       │ aprueba  │ supervisión│         │
└──────────┴──────────┴──────────┴──────────┴──────────┘
```

| Nivel | Modelo | Ejemplo |
|---|---|---|
| **0 — Autonomía total** | El agente actúa sin supervisión | Chatbot que responde preguntas frecuentes |
| **1 — Notificación** | El agente actúa, informa al humano | Agente que envía un reporte y notifica al manager |
| **2 — Aprobación** | El agente propone, humano aprueba | Agente que sugiere cambios de código, humano hace merge |
| **3 — Ejecución asistida** | Humano ejecuta, agente asiste | Agente que analiza datos, humano toma la decisión final |
| **4 — Solo humano** | El agente solo提供 información | Agente que genera un informe, humano ejecuta la acción |

### Flujo de HITL: Aprobación

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│   Agente      │────▶│  Genera      │────▶│  Solicita        │
│  razona       │     │  propuesta   │     │  aprobación      │
└──────────────┘     └──────────────┘     └────────┬─────────┘
                                                    │
                                                    ▼
                                            ┌──────────────────┐
                                            │  Humano revisa   │
                                            │                  │
                                            │  ✓ Aprobar       │
                                            │  ✗ Rechazar      │
                                            │  ✎ Editar        │
                                            └────────┬─────────┘
                                                    │
                                    ┌───────────────┼───────────────┐
                                    ▼               ▼               ▼
                            ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
                            │   Aprobado   │ │  Rechazado   │ │   Editado    │
                            │  Agente      │ │  Agente      │ │  Agente      │
                            │  ejecuta     │ │  aborta o    │ │  ajusta y    │
                            │              │ │  re intenta  │ │  re-ejecuta  │
                            └──────────────┘ └──────────────┘ └──────────────┘
```

### Implementación técnica

#### Modelo de aprobación

```python
from enum import Enum
from dataclasses import dataclass, field
from datetime import datetime
from typing import Any

class ApprovalStatus(Enum):
    PENDING = "pending"
    APPROVED = "approved"
    REJECTED = "rejected"
    EDITED = "edited"
    EXPIRED = "expired"

class RiskLevel(Enum):
    LOW = "low"           # No requiere aprobación
    MEDIUM = "medium"     # Aprobación opcional
    HIGH = "high"         # Aprobación requerida
    CRITICAL = "critical" # Aprobación de múltiples revisores

@dataclass
class ApprovalRequest:
    """Solicitud de aprobación humana para una acción del agente."""
    
    request_id: str
    action_type: str                    # Tipo de acción a aprobar
    description: str                    # Descripción legible para humanos
    proposed_action: dict               # La acción propuesta (parámetros)
    risk_level: RiskLevel
    status: ApprovalStatus = ApprovalStatus.PENDING
    reviewer: str | None = None
    review_notes: str | None = None
    created_at: datetime = field(default_factory=datetime.now)
    reviewed_at: datetime | None = None
    expires_at: datetime | None = None
    original_proposal: dict = field(default_factory=dict)  # Para edits
    
    def approve(self, reviewer: str, notes: str | None = None) -> None:
        """Aprueba la solicitud."""
        self.status = ApprovalStatus.APPROVED
        self.reviewer = reviewer
        self.review_notes = notes
        self.reviewed_at = datetime.now()
    
    def reject(self, reviewer: str, reason: str) -> None:
        """Rechaza la solicitud."""
        self.status = ApprovalStatus.REJECTED
        self.reviewer = reviewer
        self.review_notes = reason
        self.reviewed_at = datetime.now()
    
    def edit(self, reviewer: str, edited_action: dict, notes: str | None = None) -> None:
        """El humano edita la propuesta."""
        self.status = ApprovalStatus.EDITED
        self.reviewer = reviewer
        self.review_notes = notes
        self.original_proposal = self.proposed_action.copy()
        self.proposed_action = edited_action
        self.reviewed_at = datetime.now()

@dataclass
class HitlPolicy:
    """Política de HITL que define cuándo se requiere supervisión."""
    
    # Mapeo de tipo de acción → nivel de riesgo
    risk_assessment: dict[str, RiskLevel] = field(default_factory=lambda: {
        "read_data": RiskLevel.LOW,
        "query_database": RiskLevel.LOW,
        "send_email_internal": RiskLevel.MEDIUM,
        "send_email_external": RiskLevel.HIGH,
        "modify_code": RiskLevel.MEDIUM,
        "delete_data": RiskLevel.CRITICAL,
        "financial_transaction": RiskLevel.CRITICAL,
        "deploy_to_production": RiskLevel.CRITICAL,
        "create_user": RiskLevel.MEDIUM,
        "update_permissions": RiskLevel.HIGH,
    })
    
    # Si True, siempre requiere aprobación independientemente del riesgo
    always_require_approval: bool = False
    
    # Timeout para solicitudes de aprobación
    approval_timeout_minutes: int = 30
    
    # Revisores requeridos por nivel de riesgo
    required_reviewers: dict[RiskLevel, int] = field(default_factory=lambda: {
        RiskLevel.LOW: 0,
        RiskLevel.MEDIUM: 1,
        RiskLevel.HIGH: 1,
        RiskLevel.CRITICAL: 2,
    })
    
    def needs_approval(self, action_type: str) -> bool:
        """Determina si una acción requiere aprobación humana."""
        if self.always_require_approval:
            return True
        
        risk = self.risk_assessment.get(action_type, RiskLevel.HIGH)
        return risk.value in ("high", "critical")
    
    def get_risk_level(self, action_type: str) -> RiskLevel:
        """Obtiene el nivel de riesgo de una acción."""
        return self.risk_assessment.get(action_type, RiskLevel.HIGH)
```

#### Integración con el Agent Loop

```python
class HitlAgentLoop:
    """Agent Loop con soporte para Human-in-the-Loop."""
    
    def __init__(self, agent: AIAgent, policy: HitlPolicy, 
                 approval_service: ApprovalService):
        self.agent = agent
        self.policy = policy
        self.approval_service = approval_service
    
    async def run(self, user_request: str) -> str:
        """Ejecuta el Agent Loop con puntos de control HITL."""
        
        state = AgentState(user_request=user_request)
        
        while not state.is_complete():
            # Fase de razonamiento del agente
            decision = await self.agent.reason(state)
            
            # Verificar si alguna acción requiere aprobación
            for tool_call in decision.tool_calls:
                risk = self.policy.get_risk_level(tool_call.function.name)
                
                if self.policy.needs_approval(tool_call.function.name):
                    # Crear solicitud de aprobación
                    approval = await self._request_approval(tool_call, risk)
                    
                    if approval.status == ApprovalStatus.APPROVED:
                        # Continuar con la acción original
                        continue
                    
                    elif approval.status == ApprovalStatus.EDITED:
                        # Usar la versión editada por el humano
                        tool_call.function.arguments = approval.proposed_action
                    
                    elif approval.status == ApprovalStatus.REJECTED:
                        # Informar al agente que la acción fue rechazada
                        state.add_tool_result(ToolResult(
                            tool_call_id=tool_call.id,
                            content=f"Acción rechazada por {approval.reviewer}: {approval.review_notes}",
                            is_error=True
                        ))
                        continue
                    
                    elif approval.status == ApprovalStatus.EXPIRED:
                        # Timeout de aprobación
                        state.add_tool_result(ToolResult(
                            tool_call_id=tool_call.id,
                            content="Aprobación expirada por timeout",
                            is_error=True
                        ))
                        continue
            
            # Ejecutar acciones aprobadas
            state = await self.agent.act(decision, state)
        
        return state.get_final_response()
    
    async def _request_approval(self, tool_call: ToolCall, 
                                 risk: RiskLevel) -> ApprovalRequest:
        """Solicita aprobación humana para una acción."""
        
        # Generar descripción legible para humanos
        description = await self._generate_human_readable_description(tool_call)
        
        # Crear solicitud
        request = ApprovalRequest(
            request_id=str(uuid4()),
            action_type=tool_call.function.name,
            description=description,
            proposed_action=json.loads(tool_call.function.arguments),
            risk_level=risk,
            expires_at=datetime.now() + timedelta(
                minutes=self.policy.approval_timeout_minutes
            )
        )
        
        # Enviar a la interfaz de revisión (UI, email, Slack, etc.)
        await self.approval_service.create_request(request)
        
        # Esperar aprobación (con polling o WebSocket)
        approved_request = await self.approval_service.wait_for_review(
            request.request_id,
            timeout=self.policy.approval_timeout_minutes
        )
        
        return approved_request
```

### Estrategias de feedback humano

HITL no solo es sobre aprobar o rechazar. También incluye mecanismos de retroalimentación continua:

#### 1. Feedback explícito

```python
@dataclass
class UserFeedback:
    """Retroalimentación explícita del usuario sobre una acción del agente."""
    
    action_id: str
    rating: int  # 1-5
    comment: str | None = None
    correction: dict | None = None  # Corrección sugerida
    category: str | None = None     # "helpful", "incorrect", "harmful", "slow"
    timestamp: datetime = field(default_factory=datetime.now)

class FeedbackCollector:
    """Recopila y procesa retroalimentación humana."""
    
    def __init__(self, memory_store: LongTermMemory):
        self.memory_store = memory_store
    
    async def collect_feedback(self, feedback: UserFeedback) -> None:
        """Recopila retroalimentación y la almacena para aprendizaje."""
        
        # Almacenar feedback
        self.memory_store.store(
            content=f"Feedback sobre acción {feedback.action_id}: "
                    f"rating={feedback.rating}, "
                    f"category={feedback.category}, "
                    f"comment={feedback.comment}",
            memory_type="episodic",
            metadata={
                "action_id": feedback.action_id,
                "rating": feedback.rating,
                "category": feedback.category,
                "has_correction": feedback.correction is not None
            }
        )
        
        # Si hay corrección, almacenar como patrón aprendido
        if feedback.correction:
            self.memory_store.store(
                content=f"Corrección para acción {feedback.action_id}: "
                        f"En vez de {feedback.correction.get('original')}, "
                        f"debería ser {feedback.correction.get('corrected')}",
                memory_type="procedural",
                metadata={
                    "action_type": feedback.category,
                    "correction": feedback.correction
                }
            )
```

#### 2. Feedback implícito

```python
class ImplicitFeedbackAnalyzer:
    """Analiza señales implícitas de retroalimentación."""
    
    def analyze(self, agent_action: AgentAction, 
                user_behavior: UserBehavior) -> ImplicitFeedback:
        """Analiza comportamiento del usuario como feedback implícito."""
        
        signals = []
        
        # Señal 1: ¿El usuario editó la respuesta del agente?
        if user_behavior.edited_response:
            signals.append(ImplicitSignal(
                type="edit",
                weight=0.8,
                detail="Usuario modificó la respuesta"
            ))
        
        # Señal 2: ¿El usuario rechazó la acción?
        if user_behavior.rejected_action:
            signals.append(ImplicitSignal(
                type="rejection",
                weight=1.0,
                detail="Usuario rechazó la acción propuesta"
            ))
        
        # Señal 3: ¿El usuario pidió una nueva tarea similar?
        if user_behavior.requested_similar_task:
            signals.append(ImplicitSignal(
                type="retry",
                weight=0.3,
                detail="Usuario solicitó tarea similar (posible insatisfacción)"
            ))
        
        # Señal 4: ¿El usuario continuó sin comentarios?
        if user_behavior.continued_without_comment:
            signals.append(ImplicitSignal(
                type="acceptance",
                weight=0.5,
                detail="Usuario aceptó sin comentarios"
            ))
        
        # Señal 5: Tiempo de respuesta del usuario
        if user_behavior.response_time_seconds > 300:
            signals.append(ImplicitSignal(
                type="hesitation",
                weight=0.4,
                detail="El usuario tardó mucho en responder"
            ))
        
        return ImplicitFeedback(
            action_id=agent_action.id,
            signals=signals,
            overall_sentiment=self._calculate_sentiment(signals)
        )
```

### Patrones de HITL comunes

#### Patrón 1: Checkpoint de aprobación

```python
# El agente pausa antes de acciones críticas
async def checkpoint_approval(state: AgentState, 
                               action: str,
                               description: str) -> bool:
    """Checkpoint donde el agente espera aprobación humana."""
    
    if state.policy.needs_approval(action):
        approved = await approval_ui.request_approval(
            title=f"Aprobación requerida: {action}",
            description=description,
            proposed_action=state.current_action
        )
        return approved
    
    return True  # No necesita aprobación
```

#### Patrón 2: supervisión continua

```python
# El humano supervisa en tiempo real mientras el agente trabaja
class RealTimeSupervisor:
    """Supervisor que monitorea el agente en tiempo real."""
    
    async def monitor(self, agent_loop: HitlAgentLoop):
        """Monitorea el Agent Loop y puede intervenir."""
        
        async for event in agent_loop.events():
            # Mostrar cada paso al humano supervisor
            await self.ui.display_step(event)
            
            # Si el humano presiona "pausar"
            if await self.ui.check_for_pause():
                await agent_loop.pause()
                
                # Humano puede:
                # 1. Editar el plan actual
                # 2. Inyectar instrucciones adicionales
                # 3. Revertir el último paso
                # 4. Detener completamente
                
                human_input = await self.ui.get_human_input()
                
                if human_input.action == "continue":
                    await agent_loop.resume(human_input.modifications)
                elif human_input.action == "stop":
                    await agent_loop.stop()
                    break
```

#### Patrón 3: Feedback para aprendizaje

```python
# El agente aprende de la retroalimentación humana
class LearningFromFeedback:
    """Incorpora retroalimentación humana al comportamiento del agente."""
    
    async def apply_feedback(self, feedback: UserFeedback, 
                              agent: AIAgent) -> None:
        """Aplica retroalimentación para mejorar el agente."""
        
        if feedback.rating <= 2:
            # Feedback negativo: aprender qué NO hacer
            await agent.memory.store(
                content=f"EVITAR: {feedback.correction}",
                memory_type="procedural",
                importance="high"
            )
            
            # Actualizar el system prompt con la lección
            await agent.update_system_prompt(
                f"Nota importante: En situaciones similares a '{feedback.category}', "
                f"debes {feedback.correction.get('corrected')}"
            )
        
        elif feedback.rating >= 4:
            # Feedback positivo: reforzar el patrón
            await agent.memory.store(
                content=f"REFORZAR: La acción '{feedback.action_id}' "
                        f"fue bien recibida",
                memory_type="procedural",
                importance="medium"
            )
```

### HITL en diferentes dominios

| Dominio | Nivel HITL típico | Ejemplo de supervisión |
|---|---|---|
| **Desarrollo de software** | Nivel 2 (Aprobación) | Agente sugiere PR, humano revisa y hace merge |
| **Atención al cliente** | Nivel 1 (Notificación) | Agente responde preguntas simples, escala a humano en casos complejos |
| **Finanzas** | Nivel 3 (Ejecución asistida) | Agente analiza mercado, humano ejecuta trades |
| **Salud** | Nivel 3 (Ejecución asistida) | Agente sugiere diagnóstico, médico confirma |
| **Legal** | Nivel 2 (Aprobación) | Agente genera contratos, abogado revisa |
| **Content creation** | Nivel 1 (Notificación) | Agente genera contenido, humano publica |
| **Data analysis** | Nivel 0-1 | Agente genera insights automáticamente |
| **Manufacturing** | Nivel 3-4 | Agente sugiere ajustes, humano supervisa producción |

## Ejemplo

### Caso práctico: Agente de código con HITL

**Contexto**: Un agente de desarrollo que crea código con supervisión de un lead developer.

**Paso 1 — Tarea simple (Nivel 0, sin HITL)**:
```
Agente recibe: "Refactoriza la función calculate_total() para usar type hints"

Agente ejecuta automáticamente:
  → Lee el archivo
  → Agrega type hints
  → Ejecuta tests
  → Los tests pasan

Resultado: Acción completada sin supervisión (riesgo bajo)
```

**Paso 2 — Tarea moderada (Nivel 2, aprobación)**:
```
Agente recibe: "Crea un endpoint DELETE para eliminar usuarios"

Agente razona:
  "Esta acción eliminará datos de usuarios. Riesgo alto.
   Necesito aprobación antes de implementar."

Agente propone:
  ┌────────────────────────────────────────────────────┐
  │ 🔔 Solicitud de aprobación                        │
  │                                                     │
  │ Acción: Crear endpoint DELETE /users/{id}           │
  │ Riesgo: ALTO (eliminación de datos)                 │
  │                                                     │
  │ Cambios propuestos:                                 │
  │  - Nuevo archivo: src/api/delete_user.py            │
  │  - Endpoint: DELETE /users/{id}                     │
  │  - Implementa soft delete (marca como inactivo)     │
  │  - Requiere rol admin                               │
  │  - Registra auditoría                               │
  │                                                     │
  │ [✓ Aprobar]  [✗ Rechazar]  [✎ Editar]              │
  └────────────────────────────────────────────────────┘

Humano revisor (Lead Dev):
  → Lee la propuesta
  → Ve que usa soft delete (bueno)
  → Ve que requiere rol admin (bueno)
  → Ve que registra auditoría (bueno)
  → Click: "Aprobar"

Agente implementa el código.
```

**Paso 3 — Tarea crítica (Nivel 3, ejecución asistida)**:
```
Agente recibe: "Configura el deploy a producción para el nuevo servicio"

Agente razona:
  "Deploy a producción es CRÍTICO. Debo preparar todo pero
   el humano debe ejecutar el deploy final."

Agente prepara:
  → Crea Dockerfile
  → Configura CI/CD pipeline
  → Prepara health checks
  → Genera rollback plan
  
Agente informa:
  "Todo está listo para deploy. He preparado:
   - Dockerfile optimizado (multi-stage build)
   - Pipeline de CI/CD con tests automatizados
   - Health checks configurados
   - Plan de rollback documentado
   
   Necesito que ejecutes manualmente:
   aws ecs update-service --cluster prod --service new-service
   
   ¿Quieres que te guíe paso a paso?"

Humano ejecuta el deploy manualmente, guiado por el agente.
```

## Conceptos relacionados

- [[AI Agent]] — Los agentes son el sistema que HITL supervisa y controla. Sin agentes, no hay necesidad de supervisión humana.
- [[Guardrails]] — Los guardrails son reglas automatizadas que complementan HITL. Mientras HITL usa juicio humano, los guardrails usan reglas programadas.
- [[AI Safety]] — La seguridad de IA es el marco más amplio que incluye HITL como una de sus estrategias principales.
- [[Responsible AI]] — La IA responsable engloba HITL como componente esencial para construir sistemas de IA éticos y confiables.

## Tecnologías relacionadas

- **LangGraph**: Framework que soporta HITL con "human-in-the-loop" nodes en grafos de estado, permitiendo pausar y resumir el Agent Loop.
- **Modal**: Plataforma serverless que permite crear funciones HITL con aprobaciones integradas.
- **Label Studio**: Plataforma de anotación de datos con workflows HITL para entrenamiento de modelos.
- **Snorkel AI**: Framework para programación de datos con supervisión humana para etiquetado.
- **Argilla**: Plataforma de anotación de datos para LLMs con workflows HITL.
- **Anthropic Constitutional AI**: Enfoque de Anthropic para alinear modelos usando principios, complementado con supervisión humana.
- **OpenAI Moderation API**: API de moderación que complementa HITL detectando contenido problemático.

## No confundir con

- **Full automation (autonomía total)**: Un sistema completamente autónomo no tiene puntos de control humanos. HITL es lo opuesto — incorpora supervisión humana intencionalmente.
- **Human-on-the-loop**: En "humano sobre el bucle", el humano supervisa pero no participa activamente en cada decisión. HITL implica intervención directa en el ciclo de decisiones.
- **Manual process**: Un proceso manual es 100% humano. HITL combina automatización con supervisión — el agente hace la mayor parte del trabajo.
- **Feedback loop**: Un feedback loop es un mecanismo de retroalimentación genérico. HITL es un patrón específico que incluye aprobación, corrección y supervisión humana en el ciclo de un agente.
- **Guardrails**: Los guardrails son restricciones automatizadas. HITL requiere intervención humana activa, no solo reglas predefinidas.

## Antes de aprender esto

Para comprender HITL, es necesario entender:

- [[AI Agent]] — Los agentes autónomos son los sistemas que HITL supervisa. Sin comprender qué es un agente y cómo toma decisiones, no se puede entender por qué necesita supervisión humana.

## Después de aprender esto

Una vez comprendido HITL, el siguiente paso es explorar:

- [[AI Safety]] — El marco más amplio de seguridad de IA que incluye HITL, alineación, robustez y más.
- [[Responsible AI]] — Los principios y prácticas de IA responsable que guían cuándo y cómo implementar HITL de forma ética.

## Referencias

- Autodesk Research. (2023). "Human-in-the-Loop Machine Learning". https://arxiv.org/abs/2310.08560
- Amershi, S. et al. (2019). "Guidelines for Human-AI Interaction". *CHI 2019*. https://arxiv.org/abs/1810.11586
- LangChain. (2025). "Human-in-the-loop" documentation. https://python.langchain.com/docs/concepts/human_in_the_loop/
- Anthropic. (2025). "Building effective agents" — Human oversight patterns. https://docs.anthropic.com/en/docs/build-with-claude/agent-patterns
- OpenAI. (2025). "Human-in-the-loop" — Assistants API. https://platform.openai.com/docs/assistants/human-in-the-loop
- Microsoft. (2024). "Responsible AI Standard". https://www.microsoft.com/ai/responsible-ai
- Google. (2024). "Human-centered AI" documentation. https://ai.google/responsibility/human-centered-ai/
- Jobin, A. et al. (2019). "The global landscape of AI ethics guidelines". *Nature Machine Intelligence*. https://doi.org/10.1038/s42256-019-0088-2
- Likert, R. (1932). "A technique for the measurement of attitudes". *Archives of Psychology*. (Origen del concepto de escala de Likert usado en feedback HITL).

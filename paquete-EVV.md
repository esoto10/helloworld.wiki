PROCEDURE SP_CARGA_DIRECCION_ACT(
           P_CODIGO_ARCHIVO INTEGER,
           P_NOMBRE_ARCHIVO VARCHAR2,
           P_DIR_ARCHIVO VARCHAR2,
           P_USUARIO VARCHAR2
)AS

  V_COUNT INTEGER;
  V_RESPUESTA VARCHAR2(1000);
  V_RESULTADO VARCHAR2(2000);

  V_PATH_SQLLDR VARCHAR2(200);
  V_CLAVE_EVV VARCHAR2(200);
  V_USUARIO_EVV VARCHAR2(200):='EVV';
  V_PATH_ARCHIVO_CTL VARCHAR2(1000);
  V_COMANDO VARCHAR2 (1000);
  V_FECHA_IMPO DATE;

  V_PATH_ARCHIVO VARCHAR(500) :=P_DIR_ARCHIVO||'/'||P_NOMBRE_ARCHIVO;

  f utl_file.file_type;
  s varchar2(200);
  pos smallint;
  v_cantidad_cargados integer;
  p_servidor varchar2(100);
  p_username varchar2(100);
  p_password varchar2(100);
  result_ftp varchar2(100);
  p_ruta_sali varchar2(100);
 BEGIN

 UPDATE cargadirecciones
  SET ESTADO = 0,
  FECHAFINIMPORTACION = CASE WHEN FECHAINICIOIMPORTACION IS NULL THEN NULL ELSE sysdate END,
  FECHAINICIOCARGA =sysdate
  WHERE codigocargadireccion = P_CODIGO_ARCHIVO;
  
  SELECT FECHAINICIOIMPORTACION INTO V_FECHA_IMPO FROM cargadirecciones
  WHERE codigocargadireccion = P_CODIGO_ARCHIVO;

  IF V_FECHA_IMPO IS NOT NULL THEN
  
  select valor INTO p_servidor from parametro t WHERE t.codigoparametro='SERVIDOR_FTP_MS';
  select valor INTO p_username from parametro t WHERE t.codigoparametro='USUARIO_FTP_MS';
  select valor INTO p_password from parametro t WHERE t.codigoparametro='CLAVE_FTP_MS';
  /*
  result_ftp := fn_call_ftp(p_servidor,
                         p_username,
                         p_password,
                         null,
                         'verificaciones_virtuales.txt',
                         V_PATH_ARCHIVO);
  */
  
  UPDATE PARAMETRO
  SET VALOR=TO_CHAR(SYSDATE,'DD/MM/YYYY')
  WHERE CODIGOPARAMETRO='MS_FECHA_IMPORTACION';
  
  
  END IF;

  --obteniendo el comando a ejecutar
  select valor INTO V_PATH_SQLLDR from parametro t WHERE t.codigoparametro='PATH_SQLLDR';
  select valor INTO V_CLAVE_EVV from parametro t WHERE t.codigoparametro='CLAVE_EVV';
  select valor INTO V_PATH_ARCHIVO_CTL from parametro t WHERE t.codigoparametro='PATH_ARCH_CTL_DIRECC_ACT';

  V_COMANDO :=V_PATH_SQLLDR ||' '|| V_USUARIO_EVV||'/'||V_CLAVE_EVV||
            ' data='''||V_PATH_ARCHIVO||''''||
            ' control='''||V_PATH_ARCHIVO_CTL||''''||
            ' log='''||V_PATH_ARCHIVO||'.log'''||
            ' bad='''||V_PATH_ARCHIVO||'.bad''';

  --DBMS_OUTPUT.put_line('V_COMANDO:'||V_COMANDO);
 -- invocacion de la funcion que llama al programa externo sqlldr
  DBMS_OUTPUT.put_line('INICIO SQLLDR:'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
  V_RESULTADO :=fn_load_data(V_COMANDO);
  DBMS_OUTPUT.put_line('FIN SQLLDR:'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
  DBMS_OUTPUT.put_line('V_RESPUESTA:'||V_RESPUESTA);

  --ACTUALIZANDO FUENTES
  /**/
  DBMS_OUTPUT.put_line('INICIO SP_ACTUALIZA_FUENTE:'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
  SP_ACTUALIZA_FUENTE('ADMIN','direccion_tra');
  DBMS_OUTPUT.put_line('FIN SP_ACTUALIZA_FUENTE:'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
  /*
  * Proceso de De duplicacion
  */

  --MARCANDO SI EXISTE LA DIRECCION INGRESADA EN LA TABLA MAESTRA (DIRECCION)
  --ind_existe=1
  --registros postulantes para modificar
  DBMS_OUTPUT.put_line('INICIO 1 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));

 UPDATE
  (
  SELECT
  b.ind_existe ind_existe_old
  FROM DIRECCION a
  INNER JOIN direccion_tra b
  on (a.iddireccion = b.iddireccion)
  where a.estado='A'
  )SET ind_existe_old = 1;
 DBMS_OUTPUT.put_line('FIN 1 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
  --para los registros nuevos
  --actualizando fecha de actualizacion igual a la fecha de carga
  update direccion_tra t
  set t.fechaactualizacion = t.fechacarga
  where t.ind_existe = 0;

  --ind_duplicado=0 validos
  --ind_duplicado=1 -->registros duplicados en el archivo(duplicados por fuente y direccion). Se marca a todos los registros que su fecha de actualizacion sea diferente a la fecha mas reciente
  --ind_duplicado=2 -->La fecha de actualizacion del registro de la tabla DIRECCION es mas reciente que la fecha de actualizacion del registro proveniente del archivo
  --ind_duplicado=4 -->La fecha de actualizacion del registro proveniente del archivo  es mas reciente o igual que la fecha de actualizacion del registro de la tabla DIRECCION


  --ind_duplicado=1
  DBMS_OUTPUT.put_line('INICIO 2 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
  UPDATE   /*+BYPASS_UJVC*/
  (
    SELECT
    t.ind_duplicado as ind_duplicado_old
    FROM direccion_tra t
    inner join
      (SELECT
      temp.codigofuente,
      temp.tipodocumentoidentidad,
      temp.numerodocumentoidentidad,
      temp.direccion,
      max(temp.fechaactualizacion) as fechaMasReciente
      FROM direccion_tra temp
      WHERE temp.codigofuente <> 11
      group by
      temp.codigofuente,temp.tipodocumentoidentidad,temp.numerodocumentoidentidad,temp.direccion
      having  count(1)>1
      ) tablaFechaMasReciente
    on (
      t.codigofuente = tablaFechaMasReciente.codigofuente
      and t.tipodocumentoidentidad = tablaFechaMasReciente.tipodocumentoidentidad
      and t.numerodocumentoidentidad = tablaFechaMasReciente.numerodocumentoidentidad
      and t.direccion = tablaFechaMasReciente.direccion
      and t.fechaactualizacion <> tablaFechaMasReciente.fechaMasReciente
    )

  )
  set ind_duplicado_old = 1;
  DBMS_OUTPUT.put_line('FIN 2 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));

  --ind_duplicado=1
  DBMS_OUTPUT.put_line('INI 3 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
  UPDATE   /*+BYPASS_UJVC*/
  (
    SELECT
    t.ind_duplicado as ind_duplicado_old
    FROM direccion_tra t
    inner join
      (SELECT
      temp.codigofuente,
      temp.tipodocumentoidentidad,
      temp.numerodocumentoidentidad,
      temp.direccion,
      min(temp.nro_linea) as menorLinea
      FROM direccion_tra temp
      WHERE temp.codigofuente <> 11 AND temp.IND_DUPLICADO=0
      group by
      temp.codigofuente,temp.tipodocumentoidentidad,temp.numerodocumentoidentidad,temp.direccion
      having  count(1)>1
      ) tablaMenorLinea
    on (
      t.codigofuente = tablaMenorLinea.codigofuente
      and t.tipodocumentoidentidad = tablaMenorLinea.tipodocumentoidentidad
      and t.numerodocumentoidentidad = tablaMenorLinea.numerodocumentoidentidad
      and t.direccion = tablaMenorLinea.direccion
      and t.nro_linea <> tablaMenorLinea.menorLinea
    )

  )
  set ind_duplicado_old = 1;
  DBMS_OUTPUT.put_line('FIN 3 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));


  DBMS_OUTPUT.put_line('INI 4 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
  --cuando el registro se encuentra duplicado en la tabla direccion.Se actualiza el campo ind_duplicado en la tabla de trabajo
  --ind_duplicado=2 -->La fecha de actualizacion del registro de la tabla DIRECCION es mas reciente que la fecha de actualizacion del registro proveniente del archivo
  --ind_duplicado=4 -->La fecha de actualizacion del registro proveniente del archivo  es mas reciente o igual que la fecha de actualizacion del registro de la tabla DIRECCION  (NO EXISTE)
  --ind_duplicado=5 -->La fecha de actualizacion del registro proveniente del archivo  es mas reciente o igual que la fecha de actualizacion del registro de la tabla DIRECCION  (EXISTE)
  UPDATE  /*+BYPASS_UJVC*/
  ( SELECT
    t.fechaactualizacion as master_fechaactualizacion_old,
    temp.ind_duplicado as ind_duplicado_old,
    temp.fechaactualizacion as arch_fechaactualizacion_old,
    temp.ind_existe as indicador_existe
    FROM direccion_tra temp
    inner join DIRECCION t
      on(
        temp.codigofuente = t.codigofuente
        and temp.tipodocumentoidentidad = t.tipodocumentoidentidad
        and temp.numerodocumentoidentidad = t.numerodocumentoidentidad
        and temp.direccion = t.direccion
    )
    where t.estado='A' and t.codigofuente <> 11 and t.codigoresultadofuente is null
    AND TEMP.IND_DUPLICADO=0

  )
  SET
  ind_duplicado_old = (CASE WHEN master_fechaactualizacion_old>arch_fechaactualizacion_old THEN 2 ELSE
                                                                                                  CASE WHEN indicador_existe=1 THEN 5 ELSE 4 END
                                                                                                  END);

DBMS_OUTPUT.put_line('FIN 4 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));




DBMS_OUTPUT.put_line('INI 5 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));

    UPDATE  /*+BYPASS_UJVC*/
  (SELECT
    t.iddireccion as iddireccion_old,
    t.fechacarga as fechacarga_old,
    t.fechaactualizacion as fechaactualizacion_old,
    t.tipodocumentoidentidad as tipodocumentoidentidad_old,
    t.numerodocumentoidentidad as numerodocumentoidentidad_old,
    t.direccion as direccion_old,
    t.idcondiciondomicilio as idcondiciondomicilio_old,
    t.codigoubigeo as codigoubigeo_old,
    t.telefono1 as telefono1_old,
    t.telefono2 as telefono2_old,
    t.telefono3 as telefono3_old,
    t.telefono4 as telefono4_old,
    t.telefono5 as telefono5_old,
    t.codigofuente as codigofuente_old,
    t.codigoresultadofuente as codigoresultadofuente_old,
    t.prioridad as prioridad_old,
    t.usuariomodificacion as usuariomodificacion_old,
    t.fechamodificacion as fechamodificacion_old,
    t.estado as estado_old,

    temp.iddireccion as iddireccion_new,
    temp.fechacarga as fechacarga_new,
    temp.fechaactualizacion as fechaactualizacion_new,
    temp.tipodocumentoidentidad as tipodocumentoidentidad_new,
    temp.numerodocumentoidentidad as numerodocumentoidentidad_new,
    temp.direccion as direccion_new,
    temp.idcondiciondomicilio as idcondiciondomicilio_new,
    temp.codigoubigeo as codigoubigeo_new,
    temp.telefono1 as telefono1_new,
    temp.telefono2 as telefono2_new,
    temp.telefono3 as telefono3_new,
    temp.telefono4 as telefono4_new,
    temp.telefono5 as telefono5_new,
    temp.codigofuente as codigofuente_new,
    temp.codigoresultadofuente as codigoresultadofuente_new,
    temp.prioridad as prioridad_new,
    TEMP.IND_DUPLICADO as IND_DUPLICADO_new
  from DIRECCION t
  INNER JOIN direccion_tra temp
  on(
        temp.codigofuente = t.codigofuente
        and temp.tipodocumentoidentidad = t.tipodocumentoidentidad
        and temp.numerodocumentoidentidad = t.numerodocumentoidentidad
        and temp.direccion = t.direccion
  )
  WHERE t.estado='A' and t.codigofuente <> 11 and t.codigoresultadofuente is null
  AND TEMP.IND_DUPLICADO=4
  )
set
iddireccion_old              = iddireccion_new,
fechacarga_old               = fechacarga_new,
fechaactualizacion_old       = fechaactualizacion_new,
tipodocumentoidentidad_old   = tipodocumentoidentidad_new,
numerodocumentoidentidad_old = numerodocumentoidentidad_new,
direccion_old                = direccion_new,
idcondiciondomicilio_old     = idcondiciondomicilio_new,
codigoubigeo_old             = codigoubigeo_new ,
telefono1_old                = telefono1_new ,
telefono2_old                = telefono2_new ,
telefono3_old                = telefono3_new ,
telefono4_old                = telefono4_new ,
telefono5_old                = telefono5_new ,
codigofuente_old             = codigofuente_new ,
codigoresultadofuente_old    = codigoresultadofuente_new ,
prioridad_old                = prioridad_new;

DBMS_OUTPUT.put_line('FIN  5 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));



DBMS_OUTPUT.put_line('INI 5_1 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));

update/*+BYPASS_UJVC*/
(
SELECT t.estado as estado_old
  from DIRECCION t
  INNER JOIN direccion_tra temp
  on(
        temp.codigofuente = t.codigofuente
        and temp.tipodocumentoidentidad = t.tipodocumentoidentidad
        and temp.numerodocumentoidentidad = t.numerodocumentoidentidad
        and temp.direccion = t.direccion
  )
  WHERE t.codigofuente <> 11 and t.codigoresultadofuente is null
  AND TEMP.IND_DUPLICADO=5 and t.iddireccion<>temp.iddireccion
)set estado_old='I';


DBMS_OUTPUT.put_line('FIN  5_1 JOIN :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));

DELETE FROM DIRECCION t where t.estado='I';

DBMS_OUTPUT.put_line('FIN  DELETE :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));

  --REGISTRANDO LOS INSERT Y LOS UPDATES
  --INSERTS
DBMS_OUTPUT.put_line('INI INSERT :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
 insert into DIRECCION
    (codigodireccion, iddireccion, fechacarga, fechaactualizacion,
    tipodocumentoidentidad, numerodocumentoidentidad, direccion,
    idcondiciondomicilio, codigoubigeo,
    telefono1, telefono2, telefono3, telefono4, telefono5,codigofuente, codigoresultadofuente,
    prioridad, estado, usuariocreacion, fechacreacion
    )
     select
      seq_direcciones.nextval,iddireccion, fechacarga, fechaactualizacion,
      tipodocumentoidentidad, numerodocumentoidentidad, direccion,
      idcondiciondomicilio, codigoubigeo,
      telefono1, telefono2, telefono3, telefono4, telefono5,codigofuente, codigoresultadofuente,
      prioridad, 'A',P_USUARIO, SYSDATE
   from direccion_tra t
   where t.ind_existe = 0
   and t.ind_duplicado = 0;
   DBMS_OUTPUT.put_line('FIN INSERT :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
   --EL IDdireccion es nuevo
   --ind_duplicado = 0 la direccion es nueva
   --YA NO VA CON EL QUERY ANTERIOR LO REALIZA..ind_duplicado = 4 exista una direccion en la tabla maestra y la fecha de actualizacion es mas reciente o igual


  --UPDATES
  --ind_existe existan en el maestro
  --ind_duplicado no este duplicado

  --UPDATE
DBMS_OUTPUT.put_line('INI UPDATE :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));
    UPDATE  /*+BYPASS_UJVC*/
  (SELECT
    t.fechacarga as fechacarga_old,
    t.fechaactualizacion as fechaactualizacion_old,
    t.tipodocumentoidentidad as tipodocumentoidentidad_old,
    t.numerodocumentoidentidad as numerodocumentoidentidad_old,
    t.direccion as direccion_old,
    t.idcondiciondomicilio as idcondiciondomicilio_old,
    t.codigoubigeo as codigoubigeo_old,
    t.telefono1 as telefono1_old,
    t.telefono2 as telefono2_old,
    t.telefono3 as telefono3_old,
    t.telefono4 as telefono4_old,
    t.telefono5 as telefono5_old,
    t.codigofuente as codigofuente_old,
    t.codigoresultadofuente as codigoresultadofuente_old,
    t.prioridad as prioridad_old,
    t.usuariomodificacion as usuariomodificacion_old,
    t.fechamodificacion as fechamodificacion_old,

    temp.fechacarga as fechacarga_new,
    temp.fechaactualizacion as fechaactualizacion_new,
    temp.tipodocumentoidentidad as tipodocumentoidentidad_new,
    temp.numerodocumentoidentidad as numerodocumentoidentidad_new,
    temp.direccion as direccion_new,
    temp.idcondiciondomicilio as idcondiciondomicilio_new,
    temp.codigoubigeo as codigoubigeo_new,
    temp.telefono1 as telefono1_new,
    temp.telefono2 as telefono2_new,
    temp.telefono3 as telefono3_new,
    temp.telefono4 as telefono4_new,
    temp.telefono5 as telefono5_new,
    temp.codigofuente as codigofuente_new,
    temp.codigoresultadofuente as codigoresultadofuente_new,
    temp.prioridad as prioridad_new
  from DIRECCION t
  INNER JOIN direccion_tra temp
  on(t.iddireccion = temp.iddireccion)
  WHERE temp.ind_existe = 1
  and (temp.ind_duplicado = 0 OR temp.ind_duplicado = 5) and t.estado='A'
  )
set
fechacarga_old = fechacarga_new,
fechaactualizacion_old = fechaactualizacion_new,
tipodocumentoidentidad_old = tipodocumentoidentidad_new,
numerodocumentoidentidad_old = numerodocumentoidentidad_new,
direccion_old = direccion_new,
idcondiciondomicilio_old = idcondiciondomicilio_new,
codigoubigeo_old = codigoubigeo_new,
telefono1_old = telefono1_new,
telefono2_old = telefono2_new,
telefono3_old = telefono3_new,
telefono4_old = telefono4_new,
telefono5_old = telefono5_new,
codigofuente_old = codigofuente_new,
codigoresultadofuente_old= codigoresultadofuente_new,
prioridad_old = prioridad_new
  ;
DBMS_OUTPUT.put_line('FIN UPDATE :'||TO_CHAR(SYSDATE,'dd/MM/yyyy HH24:MI:SS'));


  SELECT COUNT(1) INTO v_cantidad_cargados FROM direccion_tra t;

  UPDATE cargadirecciones
  SET ESTADO = 1,
  cantidadregistroscargados=v_cantidad_cargados,
  FECHAFINCARGA =sysdate
  WHERE codigocargadireccion = P_CODIGO_ARCHIVO;

  COMMIT;

 END;
 
 
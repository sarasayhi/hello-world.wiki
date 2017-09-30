@Transactional
public interface DeviceRepository extends PagingAndSortingRepository<Device, Long> {

    @Modifying
    @Query("update Device d set d.deleted = true where d.id in :ids")
    public void deleteDeviceBatch(@Param("ids") List<Long> ids);

    @Query(value = "select d from Device d where d.deleted = false and d.areaId = :areaId")
    public List<Device> getDeviceByAreaIdAndPage(@Param("areaId") Long areaId, Pageable pageable);

    @Query(value = "select d from Device d where d.deleted = false and d.name like %:name% or d.IPAddress like %:name%")
    public List<Device> getDeviceByNameAndPage(@Param("name") String name, Pageable pageable);